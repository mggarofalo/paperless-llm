## Why

The repository has no specifications. Behaviour is described across README, docs/ and code comments, so a future change has no single place that says what the worker must keep doing. This change records what the current release (v0.5.1) does as baseline OpenSpec specs, verified against the code and tests.

## What Changes

- Add baseline specs for every operator-visible and caller-visible capability: the command line and configuration, setup checks, status and health, discovery, job processing, the organization prompt, intent validation, document notes, document sync, manual reprocessing, Paperless access, the inference runner, the Codex and Claude harnesses, operator alerts, offline evaluation, and container release.
- No application code, configuration, persisted state or documentation changes.

Out of scope:

- New behaviour of any kind. Where the code looks wrong, the spec states what it does today and the suspected bug is reported in the PR instead.
- Code paths that production cannot reach: rendering originals to page images and model-written OCR replacement. The worker always runs with existing OCR (`UseExistingOcr = true`).
- Test-only assets (the fake Paperless and fake bridge under tests/container) and developer quality scripts (complexity and coverage gates), which AGENTS.md and docs/quality.md already govern.

## Capabilities

### New Capabilities

- `cli-and-configuration`: command dispatch, help and version, exit codes, safe error output and the `PPLLM_*` settings.
- `setup-checks`: `check`, `probe`, `probe organization`, `models` and the checks `worker` and `once` run before processing.
- `status-and-health`: the offline `status` report, the `health` exit code and structured console logs.
- `document-discovery`: baseline, cursor, rotating discovery, bounded initial backfill and enrollment limits.
- `job-processing`: job states, batches, fair ordering, attempts, retry backoff, pauses, crash recovery, `retry` and the state-size cap.
- `organization-prompt`: loading the editable prompt file, the model payload and the policy fingerprint.
- `intent-validation`: the named output contract, name-to-ID resolution, field decisions and the validator rules.
- `document-notes`: rules for proposed summary notes and their append-only write.
- `document-sync`: minimal PATCH, the `needs review` marker, dry run, the operation journal and read-back verification.
- `manual-reprocessing`: `reprocess` selection, preview, idempotent submission, materialization, cancel and resume, and run status.
- `paperless-access`: the read client and narrow writer: token file, URL rules, pagination, size limits and error codes.
- `inference-runner`: harness selection, bridge process isolation, the NDJSON protocol, error mapping and the `auth` commands.
- `codex-harness`: the Pi-based ChatGPT bridge: device-code sign-in, catalog and single completion.
- `claude-harness`: the Claude Code bridge: subscription sign-in, pinned catalog and fail-closed structured output.
- `operator-alerts`: ntfy configuration, credential pause alerts, recovery notices and `alerts test`.
- `offline-evaluation`: the `PaperlessLlm.Eval` `export`, `score`, `compare` and `experiment` commands.
- `container-release`: the Docker image and Compose contract, CI container checks, release publication and channel promotion.

### Modified Capabilities

None.

## Impact

Adds files under `openspec/specs/` only (after archive). Persisted state, the prompt output contract, CLI and `PPLLM_*` names, Compose and the data sent to the model are unchanged.
