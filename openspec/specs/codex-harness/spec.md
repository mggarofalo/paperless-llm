# codex-harness Specification

## Purpose

Defines the ChatGPT harness bridge (`runner/bridge.mjs`): the pinned Pi runtime without an agent, device-code sign-in, the image-capable model catalog, and a single tool-free completion whose result is accepted only when it is complete and from the requested model.

## Requirements

### Requirement: Pinned Pi runtime without an agent
The codex bridge SHALL use the pinned Pi package `@earendil-works/pi-coding-agent` 0.99.2 through its `ModelRuntime` with the `openai-codex` provider. It SHALL NOT construct an agent session, tool dispatcher or extension loader.

#### Scenario: No agent loop
- **WHEN** the bridge handles `infer`
- **THEN** it makes one runtime completion call and never starts an agent session

### Requirement: Pi storage locations
The bridge SHALL store credentials in `<PPLLM_RUNNER_HOME>/auth.json` and the model cache in `<PPLLM_RUNNER_HOME>/models-cache.json`, SHALL point Pi's agent directory at the per-request work directory, SHALL disable model-list network refresh and refresh on start, and SHALL create files with umask 077.

#### Scenario: Agent directory isolation
- **WHEN** the bridge starts
- **THEN** Pi's agent directory is the throwaway work directory, not the auth home or a personal configuration directory

### Requirement: Device-code sign-in
`login` SHALL run Pi's OAuth login for `openai-codex` and choose the `device_code` option. Any other interactive prompt SHALL fail the login. The bridge SHALL emit a `device_code` message only for the verification URL `https://auth.openai.com/codex/device`, and SHALL emit `ready` when sign-in completes. Pi SHALL own the token exchange, storage and refresh; the project SHALL NOT handle tokens.

#### Scenario: Successful login
- **WHEN** the operator runs `auth login` and approves the code in a browser
- **THEN** the terminal shows the OpenAI device URL and code, and then `Sign-in completed.`

#### Scenario: Unsupported prompt
- **WHEN** Pi asks for anything other than choosing device-code login
- **THEN** login fails with `runner_auth_failed`

### Requirement: Status, logout and catalog
`status` SHALL emit `ready` when Pi holds OAuth credentials for `openai-codex` and `auth_required` otherwise. `logout` SHALL remove the local credentials through Pi and emit `logged_out`. `models` SHALL emit the IDs of `openai-codex` models that accept image input, from Pi's catalog without network access.

#### Scenario: Catalog offline
- **WHEN** `models` runs with no network
- **THEN** it lists Pi's image-capable `openai-codex` models, including `gpt-6-sol`

### Requirement: One completion with no tools
`infer` SHALL require OAuth credentials (`auth_required` otherwise) and a catalog model that accepts images (`model_unavailable` otherwise). It SHALL make exactly one completion call with an empty tool list, the request's reasoning level and a 16,000-token output bound. The system prompt SHALL be the instructions, then `Return exactly one JSON object conforming to this schema. No Markdown.`, then the schema JSON. The user message SHALL be the prompt text followed by any images.

#### Scenario: Model not in catalog
- **WHEN** the request names `gpt-unknown`
- **THEN** the bridge emits `model_unavailable` and the runner fails with `runner_model_unavailable`

### Requirement: Context admission check
Before calling the provider, the bridge SHALL estimate the request as the UTF-8 byte length of prompt, instructions and schema, plus 16,000 per image, plus 16,000 for output, and SHALL emit `context_limit` when the estimate exceeds the model's context window.

#### Scenario: Oversized OCR for a small window
- **WHEN** the estimate exceeds the model's context window
- **THEN** no provider call is made and the bridge emits `context_limit`

### Requirement: Strict result acceptance
The bridge SHALL classify a result that stopped with `error` or `aborted` through the shared error rules, never forwarding the provider's text. It SHALL emit `incomplete_response` when the result names a different model or provider, stopped for any reason other than `stop`, or contains a tool call. Otherwise it SHALL emit the concatenated text parts as the `result`, with validated token usage. The bridge SHALL NOT claim provider-enforced structured output; the worker validates the text.

#### Scenario: Output cut off
- **WHEN** the provider stops because it reached the token limit
- **THEN** the bridge emits `incomplete_response`

#### Scenario: Silent model substitution
- **WHEN** the provider reports a different model ID than requested
- **THEN** the bridge emits `incomplete_response` and no text is accepted
