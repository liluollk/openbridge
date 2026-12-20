# Architecture

OpenBridge is a zero-dependency Node.js CLI that lets **Claude Code** talk to any
model you already configured in **OpenCode**. It does not reimplement a model
provider: it starts a short-lived local translation proxy, launches the real
`claude` binary against that proxy, and shuts everything down when Claude Code
exits.

```
┌──────────────┐   Anthropic /v1/messages   ┌──────────────────┐   OpenAI/Anthropic   ┌────────────────────┐
│ Claude Code  │ ─────────────────────────► │ OpenBridge proxy │ ───────────────────► │ Providers / serve  │
│  (child)     │ ◄───────────────────────── │  127.0.0.1:PORT  │ ◄─────────────────── │ live OpenCode API  │
└──────────────┘        Anthropic SSE       └──────────────────┘   SSE / JSON        └────────────────────┘
        ▲                                             ▲
        │ env: ANTHROPIC_BASE_URL, models, token      │ live service catalog + active credentials,
        └─────────────────────────────────────────────┘ opencode.json, offline `opencode models`
```

## Process model

One `openbridge claude` invocation owns four things:

1. **The CLI process** (`bin/cli.js`) — parses OpenBridge flags, runs preflight,
   resolves the default model, starts the proxy, spawns `claude`, and forwards
   signals.
2. **The local proxy** (in-process HTTP server from `src/proxy.js`) — bound to
   `127.0.0.1` on an OS-assigned port. It only exists while the child runs.
3. **The Claude Code child** — spawned with an isolated environment and settings
   file so your normal `claude` sessions are untouched.
4. **Optional `opencode serve` child** — started lazily for OpenCode-managed
   providers (`opencode`, `console-*`, entitled `opencode-go`) and for stream
   truncation recovery. It is closed when the proxy exits.

Nothing is installed globally by a normal run, no daemon survives the session,
and no API keys are copied or rewritten.

## Components

| File | Responsibility |
| --- | --- |
| `bin/cli.js` | Flag parsing, preflight UI, provider/catalog discovery, proxy startup, child launch, signal forwarding, `--list` and `--version`. |
| `src/opencode.js` | Finds OpenCode, reads active credentials (live service/DB over stale `auth.json`) and `opencode.json[c]`, queries the live service catalog (`/api/model`, `/api/provider`, `/api/credential`, 5-minute cache) with offline fallback to `opencode models`, builds the chat-model catalog, resolves the default + haiku routes, owns `state.json`, and implements the `opencode serve` bridge. |
| `src/proxy.js` | HTTP server, model catalog endpoint, Anthropic ⇄ OpenAI request/response translation, SSE streaming, tool-call repair, routing, failover and session model pins. |
| `src/runner.js` | Finds the `claude` executable, builds the scoped child environment, writes the isolated settings file, forwards signals, guarantees proxy shutdown. |
| `src/spawn.js` | Cross-platform `spawn` helpers. Avoids `shell: true` with an args array (Node DEP0190 / command-injection hazard) and handles Windows `.cmd` shims through an explicit `cmd.exe /d /s /c` invocation. |
| `src/ui.js` | Animated preflight, banner, provider pills, summary panel, color-depth detection, `-p`/non-TTY degradation. |
| `src/version.js` | Reads the package version once, for the CLI and UI. |

## Startup sequence

1. **Parse flags.** OpenBridge flags must appear before the `claude` subcommand;
   everything after `claude` is forwarded to Claude Code untouched. `--claude`
   is an exact alias.
2. **Discovery.** Locate the OpenCode binary, `auth.json`, `opencode.json[c]`,
   the models cache, and the `claude` executable. Provider env vars (for
   example `OPENROUTER_API_KEY`) count as connected credentials. Active
   credentials from the live service `/api/credential` or OpenCode's SQLite
   store take priority over stale `auth.json` entries.
3. **Catalog.** Query the running OpenCode service (`/api/model`,
   `/api/provider`, `/api/credential`) for live names, presence, per-model
   protocol/base URL/headers and enabled state; hide disabled, 0-model and
   unentitled providers (including `opencode-go` without a live workspace). The
   result is cached for 5 minutes (`--refresh` bypasses it). If the service is
   unavailable or `OPENBRIDGE_LIVE_CATALOG=0` is set, fall back with a warning
   to `opencode models` + provider `/models` + cache.
4. **Resolve launch routes.** `--model` / `-m` and `--haiku-model` each take
   precedence over their respective environment variables. Each explicit
   choice, including an alias, must resolve to a routable chat model in the
   synced catalog. An unresolved choice stops startup before proxy creation,
   including on resume. Only a resolved primary override locks the session.
   Without overrides, OpenBridge uses the configured defaults, optional
   favorites and provider ranking, and restores the session model on resume.
5. **Start the proxy.** Bind `127.0.0.1:0`; expose `/v1/models` and
   `/v1/messages`.
6. **Launch Claude Code.** Pass `ANTHROPIC_BASE_URL`, a local token,
   `ANTHROPIC_DEFAULT_*_MODEL`, and `--settings <isolated file>`. An explicit
   primary selection sets `ANTHROPIC_MODEL` and supplies `--model` unless
   Claude's own arguments already specify one. An explicit Haiku selection
   sets the child's background model even when restoring a session.
7. **Cleanup.** When `claude` exits, close the proxy and any `opencode serve`
   child, restore terminal state, and exit with the child's code.

## Request path

Claude Code speaks the Anthropic Messages API. OpenBridge translates each
request to an OpenAI-compatible chat-completions request:

- **Model reference.** Claude Code only keeps gateway ids that look like
  Anthropic ids, so every model is served as
  `claude-code/<provider>/<model-id>`. `nvidia/nemotron-…` collapses the doubled
  provider segment in the served id; routing still forwards the exact raw
  upstream id.
- **Tools.** Anthropic tool definitions become OpenAI function schemas on the
  direct lane. The `opencode serve` lane serializes the same tool definitions,
  the full multi-turn transcript (including prior `tool_use`/`tool_result`
  blocks), and a bounded system prompt into its prompt, and parses tagged
  `<openbridge_tool_call>` JSON replies back into Anthropic `tool_use` blocks.
  Streamed tool arguments are buffered and repaired (`repairJson`) before being
  emitted to Claude Code. If a serve-lane model tries to invoke an OpenCode
  built-in tool instead, the permission request is auto-rejected and reported
  as `SERVE_PERMISSION_REJECTED`.
- **Thinking text.** `think` tags in model output are stripped, including when a
  tag is split across stream chunks.
- **Responses.** Non-streaming upstream responses are converted to Anthropic
  JSON; streaming responses are converted to Anthropic SSE. A complete stream
  always ends with `message_stop`, including the final content delta.

### Upstream selection

For each request the proxy decides between:

1. **`opencode serve` lane** — every provider owned by OpenCode's `opencode`
   integration (`opencode` free models, `console-*`, entitled `opencode-go`,
   and keyless live providers) runs through the local OpenCode service session
   API. `serveChat` creates a plain session (`{ title: 'openbridge' }`, no
   deny-all permission rules), pins the model, sends a `msg_`-idempotent
   prompt containing the bounded full conversation history, system instructions
   and client tool definitions, auto-rejects unexpected OpenCode built-in tool
   permissions, and polls the terminal `idle` state. The response `model`
   reports the model actually served by OpenCode, and upstream 401/403/404
   idle errors propagate so normal auth/model failover can run.
2. **Provider-native lane** — third-party providers call their own
   OpenAI-compatible (`/chat/completions`) or Anthropic-compatible (`/messages`)
   endpoint with a real user credential. `openai-responses` and
   `google-interactions` models are never sent to `/chat/completions`; they are
   skipped from direct routing or surface a clear unsupported-protocol error.
   Stream truncation retries once through `opencode serve`.

Genuine quota refusals return `429 rate_limit_error` with integer `retry-after`,
`x-should-retry: false`, a human-readable reset time, and honest retry guidance.
`OPENBRIDGE_TRANSLATION=always-openai` forces OpenAI translation even for
Claude-family ids.

## Session model memory

Claude Code sessions are identified with a stable contract, in this order:

1. Explicit headers: `x-openbridge-session-id`, then `x-claude-session-id`, then
   `x-session-id`.
2. Body metadata: `metadata.session_id` / `metadata.sessionId`, then
   `session_id` / `sessionId`.
3. Existing Claude extraction patterns from `metadata.user_id` / `user_id`.
4. The CLI `--resume <id>` / proxy `resumeSessionId` / `sessionId` fallback.

A malformed or conflicting explicit header is authoritative but invalid: it is
rejected as an ephemeral session and never falls through to body metadata or
another session's pin. Missing or ambiguous identity is likewise ephemeral
(`null`), so unrelated requests never share a saved pin. The session lookup on
the request path uses an async state read with a 5-second stat-validated cache
(and immediate post-write updates); other processes' writes invalidate it via
file metadata changes.

A `/model` pick is stored in:

```
~/.cache/openbridge/state.json          # honours XDG_CACHE_HOME
```

The file keeps at most the 100 most recent sessions and the preferred global
`lastModel` from the latest explicit foreground `/model` choice (plus any gateway
model captured from Claude's user settings before cleanup). Fresh sessions use
that saved preference, then configured defaults, then a deterministic
chat-capable fallback (StarCoder-style completion-only models are skipped from
the automatic default; when no agent-capable model remains, no default route
is resolved). `openbridge claude --resume`
reconciles that session's pin as the effective launch route/default; bare
`--resume` restores the pin when Claude sends the launch default. Modern launches
set `ANTHROPIC_DEFAULT_MODEL` and keep launch `--settings` empty (no `model` key),
so Claude's own `/model` setting outranks the fallback; `-m` locks only that run.
Route context metadata feeds `CLAUDE_CODE_MAX_CONTEXT_TOKENS`, with
`CLAUDE_CODE_DISABLE_1M_CONTEXT=1` for sub-1M routes.

The same file stores `favorites: [{ provider, modelId, addedAt, note? }]`
(deduplicated case-insensitively, capped at 50). Favorite writes use the shared
locked read-modify-write helper, preserving sessions and unknown top-level keys;
`/v1/models` exposes `is_favorite` and supports the `favorite=true|false` filter.
Auto-selection only consults favorites when `OPENBRIDGE_PREFER_FAVORITES=1`, after
explicit flags, saved session pins, and configured defaults.

Resuming must happen from the terminal. Claude Code's in-session `/resume` goes
through its background daemon, which does not inherit the local gateway
environment, so the model cannot be restored that way.

### Pin self-healing

If a stored session pin points at a provider that now returns 401/403 (expired
key, revoked access) or a route that returns `404 model_not_found`, the proxy
fails over to a working route (marking providers invalid only for credential
failures) and rewrites the session entry only after the alternative route
actually served the answer. Session pins are never saved before a request
succeeds, so a failed or missing model cannot poison a future resume.

### Aliases and pin concurrency

`opencode.json[c]` can define `aliases` and `background_model`;
`OPENBRIDGE_ALIASES` (JSON or `name=provider/model` pairs) supplies per-launch
aliases. Targets are validated against the connected chat catalog before the
proxy starts: a missing target raises `INVALID_ALIAS_TARGET`, while a malformed
map raises `INVALID_ALIAS_CONFIG`. Aliases resolve before built-in tier names,
so a configured alias wins. Tier detection is anchored to the whole model id
(`haiku`, `sonnet`, `opus`, `small-fast`, `background`, etc.); a provider model
such as `acme/opus-coder-v2` is not misclassified.

Background/alias routing checks the session's usable active route first (the
`preferredRoute`), then the requested/background route, haiku route, and default
route, skipping providers whose credentials failed in this process. If there is
no usable session route, the configured background alias or `background_model`
is used before the default.

State writes are optimistic: `state.json` carries an overall `revision`, and
each session entry carries its own `revision`. Normal and heal writes pass the
revision and expected model they read; `rememberSessionModel` compares both
inside the state lock before writing and returns `false` on a conflict. A stale
writer therefore cannot overwrite a newer user pick, and a heal cannot regress a
pin that changed while the request was in flight.

## Streaming and truncation recovery

Translated chat-completions streams request `stream_options.include_usage`.
If a provider returns HTTP 400 or 422 and names that option in a validation
error, the proxy retries once without the option before writing any events.

Foreground text streams immediately. `message_start` uses the counts available
at that point, estimating missing input from the request and starting missing
output at zero. The proxy keeps the latest reported value for each count,
including zeroes and usage-only chunks after `finish_reason`. The final
`message_delta` reports those totals. Buffered streams and JSON completions
converted to SSE have the full counts available for both events.

Cache reads (`cached_tokens`) and writes (`cache_write_tokens`) in
`prompt_tokens_details` are deducted from `prompt_tokens` and reported as
`cache_read_input_tokens` and `cache_creation_input_tokens` respectively.
Only missing output counts are estimated from text and tool argument lengths.
After a foreground truncation, the proxy adds an estimate for the recovered
text to the partial answer's output count.

Two failure modes are handled explicitly:

- **Background / alias requests** (`claude-haiku-*` and internal alias traffic)
  are buffered until the upstream stream finishes. Nothing is emitted to the
  client until a complete answer exists, so a dropped stream cannot inject a
  half sentence into Claude Code's screen.
- **Foreground requests** stream text live until the first tool call. Tool
  arguments can arrive in fragments interleaved with other calls. JSON repair
  needs the complete input, so the bridge holds each tool and the text that
  follows it until the stream finishes. It emits blocks in first-seen order,
  assigning an index only when a block opens. On truncation it drops unfinished
  tools, emits the buffered text and retries through `serveChat` at the next
  consecutive index. It surfaces an error if that recovery also fails.

`serveChat` polls an `opencode serve` session until the latest assistant message
is terminal (its `idle` item, or a stable completed legacy message), rejects on
timeout rather than returning a partial message, and never mistakes a tool-call
step for a final answer. The prompt is built from every conversation turn, with
older turns dropped first when the `OPENBRIDGE_SERVE_PROMPT_MAX_CHARS` budget is
exceeded; tool-call tags in the final answer become native `tool_use` blocks.
When a genuine quota refusal is raised, the error carries the upstream status and
`retryAfterMs` so the proxy can show reset time and retry guidance without
suggesting Go unless the workspace is entitled.

## TTY and output discipline

- Banner animation follows its actual target stream (stdout normally, stderr
  in print mode) and falls back to a plain frame when that stream is not a TTY.
  Interactive preflight steps/summary require both stdout and stderr to support
  ANSI, so a piped stdout or piped stderr never receives escape sequences.
- OpenBridge is not in `claude -p` print mode; `NO_COLOR`/`OPENBRIDGE_NO_UI=1`
  disable all ANSI output.
- Once the interactive TUI owns the terminal, the proxy is put in quiet mode so
  no background log line can corrupt the screen.
- `--verbose` writes routing and translation logs to stderr, never stdout.
- `-p`/non-TTY mode prints a one-time authentication hint instead of animation.

## Child-process safety

`src/spawn.js` never passes an args array together with `shell: true`. On
Windows, npm shims (`.cmd`/`.bat`) are resolved and invoked as:

```
cmd.exe /d /s /c "<quoted command>"
```

with `shell: false`, `windowsVerbatimArguments: true`, and MSVCRT-style argument
quoting. This removes the DEP0190 warning, avoids command injection through
model names or user paths, and keeps behavior identical on macOS and Linux.

Temporary Claude `--settings` files are created in a dedicated per-launch
directory (`<cache>/openbridge/launch-settings-<pid>-<timestamp>/settings.json`)
with restricted permissions (`0700` directory, `0600` file where supported).
They are removed on normal exit and signal shutdown; a startup sweep removes
stale launch-settings files/directories older than 24 hours left by crashes
while preserving fresh ones and `state.json`.

Process-tree cleanup is shared by `opencode serve` and `opencode models`:

- **POSIX (Linux/macOS):** children are spawned in their own process group
  (`detached: true`). Cleanup sends `SIGTERM` to the whole group
  (`process.kill(-pid, 'SIGTERM')`) and escalates to `SIGKILL` after a 1.5s
  grace period if the child has not exited; exit/close events cancel the
  escalation timer. If the child was not a group leader, it falls back to
  `child.kill()`.
- **Windows:** cleanup runs `taskkill /pid <pid> /T /F` so `.cmd`/`.bat` shims
  and their real child processes are terminated together. If `taskkill` cannot
  be spawned, errors, or exits non-zero, cleanup falls back to `child.kill`.
- **Pending `opencode serve` startup:** `closeServe` aborts the startup
  `AbortController`, kills the spawning child, awaits pending startup for up to
  500ms, and closes any server that resolves late instead of caching it.
  Startup timeout/abort paths remove data and abort listeners and clear timers;
  `server.close()` and `proxy.close()` are safe to call more than once.

## Testing

`test/proxy.test.js` is a dependency-free `node:test` suite covering:

- model-id serving and normalization
- routing and provider failover
- live service catalog sync, credential priority, console/keyless providers and `opencode-go` gating
- `serveChat` full-history/tool prompt serialization, tool-call parsing, permission auto-reject, quota messaging, failover status propagation, and dead-server recovery
- SSE conversion, tool-call repair, think-tag stripping
- per-session model isolation and resume
- truncation recovery and timeout rejection
- poisoned-pin healing and compliance checks (no keyless public-lane/spoofed identity code)

Run it with `npm test`. No network or external service is required: upstream
calls are stubbed.

## Extending

- **New built-in provider:** add an entry keyed by provider ID with `baseUrl`
  and `compat` in `PROVIDER_DIRECTORY` in `src/opencode.js`. For environment
  credentials, `envKeyNamesFor` checks names from the model cache's `env`
  list first, then a name derived from the provider ID (e.g. `my-provider`
  becomes `MY_PROVIDER_API_KEY`). Add the ID to `PROVIDER_PRIORITY` if it
  should be preferred during default route selection.
- **New wire format:** add a translator in `src/proxy.js` and select it in the
  request/response path; keep the Anthropic surface stable.
- **New UI:** keep the `src/ui.js` degradation contract (TTY, `NO_COLOR`,
  `OPENBRIDGE_NO_UI`, print mode) so automation never receives ANSI noise.

## Design constraints

- **Zero runtime dependencies.** Only Node built-ins.
- **Local only.** The proxy binds to `127.0.0.1`; credentials never leave the
  machine except in requests to the provider you configured.
- **Small, single-purpose modules.** `src/proxy.js` is intentionally the largest
  file because it is the protocol boundary; new behavior should be added as
  focused helpers with tests.
- **Never regress the Claude Code screen.** Background work is silent; only the
  foreground request may stream.
