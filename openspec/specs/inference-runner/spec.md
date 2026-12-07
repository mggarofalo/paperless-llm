# inference-runner Specification

## Purpose

Defines the harness-neutral runner: the two harness profiles selected by `PPLLM_HARNESS`, the isolated bridge child process and its environment allowlist, the NDJSON protocol, request and output limits, error code mapping and the `auth` commands. Code: `src/PaperlessLlm/Runner` and `runner/protocol.mjs`, `runner/errors.mjs`.

## Requirements

### Requirement: Codex harness profile
`PPLLM_HARNESS=codex` SHALL select account name `ChatGPT`, bridge `runner/bridge.mjs`, auth subdirectory `pi`, default model `gpt-6-sol`, device-code sign-in at `https://auth.openai.com/codex/device`, and fingerprint `pi-0.99.2`.

#### Scenario: Default harness
- **WHEN** `PPLLM_HARNESS` is unset
- **THEN** the worker uses the codex profile and `/data/auth/pi`

### Requirement: Claude harness profile
`PPLLM_HARNESS=claude` SHALL select account name `Claude`, bridge `runner/claude-bridge.mjs`, auth subdirectory `claude`, default model `claude-sonnet-5-5`, sign-in through the harness's own terminal prompt, and fingerprint `claude-code-2.1.314`.

#### Scenario: Claude selected
- **WHEN** `PPLLM_HARNESS=claude`
- **THEN** the worker uses `runner/claude-bridge.mjs` and `/data/auth/claude`

### Requirement: Separate credentials per harness
Each harness SHALL keep its credentials in its own auth subdirectory, so switching harness does not remove the other's sign-in.

#### Scenario: Switch back to codex
- **WHEN** the operator signs in with claude, then sets `PPLLM_HARNESS=codex` again
- **THEN** the worker uses the existing credentials in `/data/auth/pi`

### Requirement: Isolated bridge process
Each runner operation SHALL start `node <bridge> <command>` in a new work directory `<home>/work/<random>`, which SHALL be deleted after the process exits. The auth home SHALL be created with mode 0700.

#### Scenario: Work directory cleanup
- **WHEN** an inference request finishes or fails
- **THEN** its work directory no longer exists

### Requirement: Bridge environment allowlist
The child environment SHALL be cleared and rebuilt with only `PATH`, `SystemRoot`, `WINDIR` and `PATHEXT` from the parent; `HOME`, `USERPROFILE`, `APPDATA`, `LOCALAPPDATA`, `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, `TMPDIR`, `TMP` and `TEMP` set to the work directory; `PPLLM_RUNNER_HOME` set to the harness auth home; and `NO_COLOR=1`. The Paperless token, provider API keys, proxy settings and `NODE_OPTIONS` SHALL NOT cross.

#### Scenario: API key in the parent environment
- **WHEN** `OPENAI_API_KEY` and `ANTHROPIC_API_KEY` are set for the worker process
- **THEN** neither variable is present in the bridge's environment

### Requirement: One operation per auth home
Each runner operation SHALL hold an exclusive lock on `<home>/.runner.lock` while its child runs. A second operation on the same home SHALL fail at once with `runner_busy`.

#### Scenario: Login during inference
- **WHEN** the worker is mid-inference and the operator starts `auth login` against the same auth volume
- **THEN** the login fails with `runner_busy`

### Requirement: Deadlines
Sign-in SHALL time out after 20 minutes and every other operation after 5 minutes. On timeout the runner SHALL kill the whole child process tree and fail with `runner_timeout`.

#### Scenario: Provider hangs
- **WHEN** an inference request gets no answer for 5 minutes
- **THEN** the bridge process tree is killed and the attempt fails with `runner_timeout`

### Requirement: Inference request limits
Before starting a bridge, the runner SHALL reject a blank model, more than 10 images or a prompt over 2,000,000 characters (`runner_input_invalid`); an image that is not a `data:image/png;base64,` or `data:image/jpeg;base64,` URL (`runner_image_invalid`); images totalling over 42 MiB (`runner_input_limit`); and a reasoning level other than `low`, `medium` or `high`.

#### Scenario: GIF image
- **WHEN** a request includes a `data:image/gif;base64,…` image
- **THEN** it fails with `runner_image_invalid` and no process starts

### Requirement: Inference request body
The runner SHALL send `{model, instructions, prompt, images, schema, reasoning}` as JSON on the child's stdin. The worker SHALL always request reasoning `low`.

#### Scenario: Worker request
- **WHEN** the worker runs inference for a document
- **THEN** the bridge receives `reasoning` `low`, an empty `images` array and the named schema

### Requirement: NDJSON protocol
A bridge SHALL write one JSON object per line on stdout, using the message types `result` (`text`, optional `usage`), `device_code` (`url`, `code`), `ready`, `auth_required`, `models` (`models` array), `logged_out` and `error` (`code`). A bridge SHALL read at most 48 MiB of stdin (`input_limit`) and SHALL reject an unknown command.

#### Scenario: Status reply
- **WHEN** the runner asks a signed-in bridge for `status`
- **THEN** the bridge writes `{"type":"ready"}` and a newline

### Requirement: Protocol reading limits
The runner SHALL accept at most 4 MiB of stdout (`runner_output_limit`), SHALL fail with `runner_protocol_invalid` on a line that is not JSON or a final line without a newline, and SHALL discard stderr. An inference with no `result` message SHALL fail with `runner_missing_result`.

#### Scenario: Debug print on stdout
- **WHEN** a bridge writes a non-JSON line to stdout
- **THEN** the request fails with `runner_protocol_invalid`

### Requirement: Token usage
When a `result` carries `usage` with non-negative integer `input`, `output`, `cacheRead` and `cacheWrite`, the runner SHALL report them as the job's `Usage`. A missing or partly invalid usage object SHALL be reported as null, never as zeros. Usage SHALL NOT be presented as billing data.

#### Scenario: Usage missing a field
- **WHEN** `usage` has `input` and `output` but no `cacheWrite`
- **THEN** the job's `Usage` is null

### Requirement: Bridge exit codes
A bridge SHALL exit 22 for `rate_limited`, 20 for `auth_required` and 21 for any other error. The runner SHALL turn exit 22 or a `rate_limited` message into a rate-limit pause (`rate_limited`), and exit 20, or an `auth_required` message from any command except `status`, into a sign-in pause (`auth_required`).

#### Scenario: Expired sign-in
- **WHEN** a bridge exits 20 during inference
- **THEN** the job pauses with `auth_required` and keeps its attempt

### Requirement: Error code allowlist
For any other non-zero exit, the runner SHALL fail with `runner_<code>` when the last error code is one of `model_unavailable`, `context_limit`, `image_invalid`, `input_limit`, `incomplete_response`, `image_rejected`, `model_access_denied`, `access_denied`, `transport_failed`, `provider_unavailable`, `request_rejected`, `auth_failed`, `inference_failed`, `harness_unsafe` or `harness_unavailable`, and with `runner_request_failed` otherwise.

#### Scenario: Unlisted code
- **WHEN** a bridge exits 21 with error code `something_new`
- **THEN** the runner fails with `runner_request_failed`

#### Scenario: Listed code
- **WHEN** a bridge exits 21 with error code `harness_unsafe`
- **THEN** the runner fails with `runner_harness_unsafe`

### Requirement: Shared error classification
Both bridges SHALL classify a thrown error by its message, first match wins: rate or usage limits and 429 as `rate_limited`; invalid image errors as `image_rejected`; unavailable model errors as `model_access_denied`; 401, unauthorized, expired token, `invalid_grant` or failed refresh as `auth_required`; 403 or forbidden as `access_denied`; network, DNS, TLS or socket errors as `transport_failed`; any 5xx as `provider_unavailable`; 400 or `invalid_request` as `request_rejected`.

#### Scenario: Network down
- **WHEN** the provider call throws `fetch failed` with cause code `ECONNREFUSED`
- **THEN** the bridge emits `transport_failed`

#### Scenario: Usage limit text
- **WHEN** the provider error says `usage limit reached`
- **THEN** the bridge emits `rate_limited` and exits 22

### Requirement: Unclassified errors
The internal codes `context_limit`, `image_invalid`, `input_limit`, `incomplete_response`, `harness_unsafe` and `harness_unavailable` SHALL pass through classification unchanged. Any other error SHALL be `auth_failed` during sign-in and `inference_failed` otherwise. Provider error text SHALL never cross the protocol.

#### Scenario: Unknown provider failure
- **WHEN** inference throws an error whose text matches no rule
- **THEN** the bridge emits `inference_failed` without the text

### Requirement: Sign-in commands
`auth login`, `auth status` and `auth logout` SHALL act on the configured harness only; other forms SHALL fail with `Use auth login, auth status or auth logout.` `auth status` SHALL print `{"Harness":"<name>","SignedIn":<bool>}` and exit 0. Sign-in SHALL need no inbound port, callback listener or tunnel.

#### Scenario: Fresh volume
- **WHEN** `PPLLM_HARNESS=claude` and the auth volume is empty
- **THEN** `auth status` prints `{"Harness":"claude","SignedIn":false}` and exits 0

### Requirement: Sign-in confirmations
`auth login` SHALL print `Sign-in completed. Credentials are stored in the auth volume.` on success. `auth logout` SHALL print `Local credentials removed. Use your <Account> account settings for remote revocation.`

#### Scenario: Codex logout
- **WHEN** the operator runs `auth logout` with the codex harness
- **THEN** the output ends with `Use your ChatGPT account settings for remote revocation.`

### Requirement: Device-code relay
For a device-code harness, the runner SHALL relay a `device_code` message only when its URL exactly equals the profile's trusted URL and its code is at most 32 ASCII letters, digits or hyphens; otherwise it SHALL fail with `runner_device_code_invalid`. It SHALL print `Open <url> in your browser and enter code: <code>` and `Waiting for approval. Keep this command running.`

#### Scenario: Unexpected URL
- **WHEN** the bridge reports a device code with URL `https://example.com/device`
- **THEN** login fails with `runner_device_code_invalid` and the URL is not printed

### Requirement: Terminal sign-in
For a terminal harness, `auth login` SHALL first print `Signing in to <Account>. Open the printed link in any browser, approve, then paste the code here.`, then attach the bridge directly to the terminal without parsing its output. Exit 22 SHALL be a rate-limit error; any other non-zero exit SHALL fail with `runner_sign_in_failed`. After a zero exit, the runner SHALL run `status` and fail with `runner_sign_in_incomplete` unless it reports `ready`.

#### Scenario: Browser code never pasted
- **WHEN** the Claude login exits 0 but no subscription sign-in was saved
- **THEN** `auth login` fails with `runner_sign_in_incomplete`
