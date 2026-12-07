# cli-and-configuration Specification

## Purpose

Defines how the `PaperlessLlm.dll` command line dispatches commands, reports errors and exit codes, and reads its `PPLLM_*` settings, including defaults, allowed ranges and which commands need Paperless settings. Code: `src/PaperlessLlm/Program.cs` and `OrganizerCli.cs`.

## Requirements

### Requirement: Command dispatch
The `PaperlessLlm.dll` executable SHALL take the command as its first argument and SHALL run `worker` when no argument is given. It SHALL accept these commands: `worker`, `once`, `status`, `health`, `retry`, `reprocess`, `runs`, `auth`, `models`, `probe`, `check`, `alerts`, `help`/`--help` and `version`/`--version`. Any other command SHALL fail with the message `Unknown command. Run --help.` and exit status 1.

#### Scenario: No arguments
- **WHEN** the container starts with no command arguments
- **THEN** the `worker` command runs

#### Scenario: Unknown command
- **WHEN** the operator runs `PaperlessLlm.dll frobnicate` with a valid harness setting
- **THEN** stderr shows `Unknown command. Run --help.` and the exit status is 1

### Requirement: Help and version
`help` and `--help` SHALL print a usage summary of every command and exit 0 without reading any configuration. `version` and `--version` SHALL print the assembly version as `MAJOR.MINOR.PATCH` and exit 0.

#### Scenario: Version in the release image
- **WHEN** the operator runs `docker run --rm --read-only --tmpfs /tmp ghcr.io/mggarofalo/paperless-llm:v0.5.1 --version`
- **THEN** stdout is exactly `0.5.1` and the exit status is 0

#### Scenario: Help needs no configuration
- **WHEN** `--help` runs with no `PPLLM_*` variables set
- **THEN** the usage summary prints and the exit status is 0

### Requirement: Exit codes and safe error output
A command that succeeds SHALL exit 0. Cancellation by Ctrl+C SHALL exit 130. A configuration, authentication, inference, Paperless, prompt or alert-delivery error SHALL print its own fixed message to stderr and exit 1. Any other exception SHALL print only `Operation failed. Check configuration, volume access and service connectivity.` and exit 1, so provider responses, document text and credential paths never reach the console.

#### Scenario: Unexpected exception
- **WHEN** an unexpected exception carrying document text escapes a command
- **THEN** stderr shows only the generic `Operation failed...` line and the exit status is 1

#### Scenario: Interrupted command
- **WHEN** the operator presses Ctrl+C while `once` is running
- **THEN** the command stops and the exit status is 130

### Requirement: Settings come from PPLLM environment variables
Every setting SHALL be read from an environment variable named `PPLLM_<NAME>`. An empty value SHALL be treated the same as an unset value, because Compose passes unset optional values as empty strings. Each command SHALL read only the settings it needs, so a bad alert or Paperless setting cannot block `auth`, `models` or `probe`.

#### Scenario: Empty model selects the harness default
- **WHEN** Compose passes `PPLLM_MODEL=` with `PPLLM_HARNESS=claude`
- **THEN** the model is `claude-sonnet-5-5`

#### Scenario: Alert typo does not block sign-in
- **WHEN** `PPLLM_NTFY_URL` holds an invalid value and the operator runs `auth status`
- **THEN** the command does not read the alert settings and reports sign-in status normally

### Requirement: Harness and policy settings
The worker SHALL default `PPLLM_HARNESS` to `codex` (allowed: `codex`, `claude`), `PPLLM_MODEL` to the harness default (`gpt-6-sol` or `claude-sonnet-5-5`), `PPLLM_TAG` to `needs review`, `PPLLM_DRY_RUN` to `false` (allowed: `true` or `false` in any letter case) and `PPLLM_PROMPT_FILE` to `prompts/organization.txt` beside the executable. A bad harness SHALL fail with `PPLLM_HARNESS must be codex or claude.` and a bad dry-run value with `PPLLM_DRY_RUN must be true or false.`, each with exit 1.

#### Scenario: Unknown harness
- **WHEN** `PPLLM_HARNESS=gemini` and the operator runs `models`
- **THEN** stderr shows `PPLLM_HARNESS must be codex or claude.` and the exit status is 1

#### Scenario: Dry run in capitals
- **WHEN** `PPLLM_DRY_RUN=TRUE`
- **THEN** dry run is on

#### Scenario: Prompt path in the image
- **WHEN** `PPLLM_PROMPT_FILE` is unset in the release image
- **THEN** the worker reads `/app/prompts/organization.txt`

### Requirement: Schedule and capacity settings
The worker SHALL default and bound these integers: `PPLLM_POLL_SECONDS` 3600 (60 to 86400), `PPLLM_BATCH_SIZE` 5 (1 to 100), `PPLLM_BACKFILL_LIMIT` 0 (0 to 100) and `PPLLM_MAX_STATE_MIB` 2048 (100 to 1048576). A value outside its range, or one that does not parse, SHALL fail with `PPLLM_<NAME> must be between <min> and <max>.` and exit 1.

#### Scenario: Poll interval too short
- **WHEN** `PPLLM_POLL_SECONDS=30` and the operator runs `status`
- **THEN** stderr shows `PPLLM_POLL_SECONDS must be between 60 and 86400.` and the exit status is 1

#### Scenario: Batch size not a number
- **WHEN** `PPLLM_BATCH_SIZE=five`
- **THEN** the command fails with `PPLLM_BATCH_SIZE must be between 1 and 100.`

### Requirement: Path settings
The worker SHALL default `PPLLM_STATE_DIRECTORY` to `/data/state`, `PPLLM_AUDIT_DIRECTORY` to `/data/audit` (journals go in its `operations` subdirectory), `PPLLM_AUTH_DIRECTORY` to `/data/auth`, `PPLLM_RUNNER_HOME` to `$PPLLM_AUTH_DIRECTORY/pi` for codex or `$PPLLM_AUTH_DIRECTORY/claude` for claude, `PPLLM_RUNNER_BRIDGE` to `runner/bridge.mjs` or `runner/claude-bridge.mjs` beside the executable, and `PPLLM_NODE` to `node`.

#### Scenario: Claude runner home
- **WHEN** `PPLLM_HARNESS=claude` and `PPLLM_RUNNER_HOME` is unset
- **THEN** the bridge's auth home is `/data/auth/claude`

#### Scenario: Native deployment paths
- **WHEN** a native deployment sets `PPLLM_STATE_DIRECTORY=/srv/ppllm/state`
- **THEN** jobs are stored under `/srv/ppllm/state/jobs`

### Requirement: Paperless settings are required only where Paperless is used
`worker`, `once`, `check` and `retry` SHALL require `PPLLM_PAPERLESS_URL` and `PPLLM_PAPERLESS_TOKEN_FILE`, and SHALL fail with `Set PPLLM_<NAME>.` and exit 1 when either is missing. `status`, `health`, `auth`, `models`, `probe` and `alerts` SHALL NOT need them. `reprocess` SHALL need them only for selections that read Paperless (`--missing-summary` or `--include-unenrolled`).

#### Scenario: Missing Paperless URL
- **WHEN** `PPLLM_PAPERLESS_URL` is unset and the operator runs `check`
- **THEN** stderr shows `Set PPLLM_PAPERLESS_URL.` and the exit status is 1

#### Scenario: Status without Paperless settings
- **WHEN** no Paperless variables are set and the operator runs `status`
- **THEN** the command reads local state and exits 0
