# claude-harness Specification

## Purpose

Defines the Claude harness bridge (`runner/claude-bridge.mjs`): the pinned, unmodified Claude Code binary, subscription-only sign-in, the pinned model catalog, the locked-down print run, and the fail-closed checks on tools, MCP servers, model fallback and structured output.

## Requirements

### Requirement: Pinned, unmodified Claude Code binary
The claude bridge SHALL run the native Claude Code binary from the pinned `@anthropic-ai/claude-code` 2.1.314 platform package for the current OS and architecture (using the `-musl` package on non-glibc Linux), resolved directly without running package install scripts. A missing binary SHALL fail with `harness_unavailable`. The bridge SHALL NOT use subscription OAuth itself, Pi's Anthropic provider or the Agent SDK.

#### Scenario: Binary missing
- **WHEN** the platform package for the current architecture is not installed
- **THEN** every command fails with `harness_unavailable`

### Requirement: Allowlisted CLI environment
The bridge SHALL start Claude Code with only the OS, home, config, cache and temp variables from its own environment (`PATH`, `SystemRoot`, `WINDIR`, `PATHEXT`, `HOME`, `USERPROFILE`, `APPDATA`, `LOCALAPPDATA`, `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, `TMPDIR`, `TMP`, `TEMP`) and `NO_COLOR`. Provider API keys and tokens SHALL never reach the CLI, so a run cannot switch to separately billed access.

#### Scenario: API key cannot switch billing
- **WHEN** an `ANTHROPIC_API_KEY` somehow reaches the bridge process
- **THEN** the Claude Code process does not receive it

### Requirement: Fixed CLI settings
The bridge SHALL set `CLAUDE_CONFIG_DIR` to the auth home, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, `DISABLE_AUTOUPDATER=1` and `CLAUDE_CODE_MAX_OUTPUT_TOKENS=16000` for every Claude Code process.

#### Scenario: Credentials stay in the auth volume
- **WHEN** the operator signs in with the claude harness
- **THEN** Claude Code stores its credentials under `/data/auth/claude`

### Requirement: Subscription sign-in only
`login` SHALL run `claude auth login --claudeai` attached to the terminal and fail with `auth_failed` on a non-zero exit. Signed-in status SHALL require `claude auth status` to report `loggedIn: true` and `authMethod: "claude.ai"`; an API-key Console login or unparseable output SHALL count as signed out. `status` SHALL emit `ready` or `auth_required` accordingly.

#### Scenario: Console API login
- **WHEN** the auth home holds a Console API-key login
- **THEN** `auth status` reports `SignedIn: false`

### Requirement: Confirmed logout
`logout` SHALL run `claude auth logout` and SHALL emit `logged_out` only when the command exits 0 and a follow-up status check shows no subscription sign-in; otherwise it SHALL fail with `auth_failed`.

#### Scenario: Logout leaves a login behind
- **WHEN** `claude auth logout` exits 0 but status still reports a claude.ai login
- **THEN** the bridge fails with `auth_failed` instead of reporting success

### Requirement: Pinned model catalog
`models` SHALL emit the list pinned with the CLI version: `claude-haiku-5-5`, `claude-sonnet-5-5`, `claude-opus-5-5` and `claude-fable-5-1`, without network access. `infer` SHALL emit `model_unavailable` for any other model.

#### Scenario: Unlisted model
- **WHEN** a request names `claude-sonnet-4`
- **THEN** the bridge emits `model_unavailable`

### Requirement: Locked-down print run
`infer` SHALL require a subscription sign-in (`auth_required` otherwise) and SHALL run one `claude -p` with stream-JSON input and output, `--model <model>`, `--effort <reasoning>`, `--max-turns 3`, `--json-schema <schema>`, `--system-prompt-file <file>`, `--tools ""`, `--disallowedTools mcp__*`, `--strict-mcp-config`, `--setting-sources ""`, `--disable-slash-commands`, `--no-session-persistence` and `--permission-mode dontAsk`.

#### Scenario: No tools offered
- **WHEN** a request runs
- **THEN** Claude Code starts with an empty built-in tool list, no MCP servers and no settings sources

### Requirement: Prompt and evidence never in arguments
The bridge SHALL write the system prompt to a 0600 file in the work directory and SHALL send the user message, with any images as base64 content blocks, through stdin. Neither SHALL appear in the process arguments. Stdout over 4 MiB SHALL fail with `incomplete_response`.

#### Scenario: Prompt never in argv
- **WHEN** a request runs
- **THEN** the process arguments contain the schema and file path but not the instructions or OCR

### Requirement: Fail closed on tools or MCP
The bridge SHALL stop the CLI and emit `harness_unsafe` when the init message lists any tool other than `StructuredOutput`, lists any MCP server, or the model calls any tool other than `StructuredOutput`.

#### Scenario: New CLI version exposes a tool
- **WHEN** the init message lists `Bash` among the tools
- **THEN** the run is stopped and the bridge emits `harness_unsafe`

### Requirement: Typed assistant errors
The bridge SHALL map a typed assistant error to a fixed code: `authentication_failed` to `auth_required`, `rate_limit` to `rate_limited`, `billing_error` to `access_denied`, `invalid_request` to `request_rejected`, `server_error` to `provider_unavailable`, `max_output_tokens` to `incomplete_response`, and any other to `inference_failed`. An error result SHALL be classified by its API status code only. Claude Code's error text SHALL NOT be forwarded.

#### Scenario: Plan usage limit
- **WHEN** the assistant message carries error `rate_limit`
- **THEN** the bridge emits `rate_limited` and the worker pauses without consuming an attempt

### Requirement: Strict result acceptance
The bridge SHALL emit `incomplete_response` when there is no result, the result subtype starts with `error_max`, `modelUsage` names anything other than exactly the requested model (such as an automatic fallback), or `structured_output` is not a JSON object. Otherwise it SHALL emit the structured object as JSON text with input, output, cache-read and cache-creation token counts, and SHALL NOT forward Claude Code's cost figure.

#### Scenario: Model fallback
- **WHEN** the result's `modelUsage` lists `claude-haiku-5-5` for a `claude-sonnet-5-5` request
- **THEN** the bridge emits `incomplete_response`

#### Scenario: Turn limit
- **WHEN** the result subtype is `error_max_turns`
- **THEN** the bridge emits `incomplete_response`
