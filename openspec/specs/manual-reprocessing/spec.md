# manual-reprocessing Specification

## Purpose

Defines operator-driven reprocessing: the `reprocess` selection options and skip reasons, preview, idempotent submission, how the worker materializes run items into jobs, notes-only runs, cancel and resume, and run status. Reprocessing is always manual; there is no recurring schedule.

## Requirements

### Requirement: Reprocess command options
`reprocess` SHALL accept either a single positive document ID as its only argument (`reprocess 123`), or exactly one of `--all` and `--ids LIST`, plus `--preview`, `--json`, `--processed-before TIMESTAMP`, `--missing-summary`, `--notes-only`, `--request-id ID`, `--include-unenrolled` and `--limit N` (1 to 10,000, default 10,000). A timestamp without an offset SHALL be read as UTC.

#### Scenario: Single document
- **WHEN** the operator runs `reprocess 123`
- **THEN** the selection is document 123 with no other filters

#### Scenario: Single document with preview
- **WHEN** the operator runs `reprocess 123 --preview`
- **THEN** the command fails with `Unknown reprocessing option. Run --help.`; `reprocess --ids 123 --preview` is the supported form

#### Scenario: Both selectors
- **WHEN** the operator runs `reprocess --all --ids 4`
- **THEN** the command fails with `Choose --all or --ids ID,ID-RANGE.` and exits 1

### Requirement: Reprocess option errors
The command SHALL exit 1 with a fixed message for an unknown option (`Unknown reprocessing option. Run --help.`), a repeated option (`Duplicate reprocessing option.`), an option without its value (`Missing option value.`), a `--limit` outside its range, an unparseable timestamp, and `--include-unenrolled` without both `--all` and `--limit` (`Historical enrollment requires --all --include-unenrolled --limit N.`).

#### Scenario: Unbounded history
- **WHEN** the operator runs `reprocess --all --include-unenrolled`
- **THEN** the command fails with `Historical enrollment requires --all --include-unenrolled --limit N.`

#### Scenario: Repeated option
- **WHEN** the operator passes `--preview` twice
- **THEN** the command fails with `Duplicate reprocessing option.`

### Requirement: ID lists and ranges
`--ids` SHALL accept comma-separated positive IDs and inclusive ranges such as `1,4-9`. Duplicates SHALL be removed and IDs sorted. A range whose end is below its start, a range of more than 10,000 IDs, a non-positive or malformed ID, or more than 10,000 IDs in total SHALL fail with exit 1.

#### Scenario: Mixed list
- **WHEN** the operator passes `--ids 9,1,4-6,5`
- **THEN** the selection is IDs 1, 4, 5, 6 and 9

#### Scenario: Reversed range
- **WHEN** the operator passes `--ids 9-4`
- **THEN** the command fails with `Invalid or oversized document range.`

### Requirement: Selection scope
Selection SHALL require an initialized checkpoint (`Start the worker once before submitting reprocessing.`). `--all` SHALL select every enrolled document. Each item SHALL record the document ID, the current job ID as the previous job ID (or null), a newly planned job ID and a skip reason when one applies.

#### Scenario: Before first run
- **WHEN** the operator runs `reprocess --all` on a volume with no checkpoint
- **THEN** the command fails with `Start the worker once before submitting reprocessing.`

### Requirement: Eligibility skip reasons
Selection SHALL give the first matching skip reason: `not_enrolled` when no job exists, unless `--include-unenrolled` is set without `--processed-before`; `not_completed` when the job is not `Completed`, so pending, running, retrying and failed jobs are never replaced; and `processed_after_cutoff` when `--processed-before` is set and the job completed at or after it or has no completion time.

#### Scenario: Failed job selected
- **WHEN** document 7 has a `Failed` job and the operator selects `--ids 7`
- **THEN** the item is skipped with `not_completed`

#### Scenario: Cutoff
- **WHEN** `--processed-before 2026-10-01T00:00:00Z` and a job completed on 2026-10-03
- **THEN** that item is skipped with `processed_after_cutoff`

### Requirement: Missing-summary skip reasons
With `--missing-summary`, an otherwise eligible item SHALL be checked against the live document: `notes_unavailable` when Paperless returns no notes collection, `summary_exists` when a note starts with the generated heading, and `not_visible` when Paperless returns 404.

#### Scenario: Missing summary reads live notes
- **WHEN** `--missing-summary` is set and the live document already has a note starting with the generated heading
- **THEN** the item is skipped with `summary_exists`, whatever the saved job snapshot says

### Requirement: Historical enrollment is bounded
With `--include-unenrolled`, selection SHALL page through every visible document in ascending ID order and add it to the enrolled set. It SHALL fail without submitting anything when the combined set exceeds `--limit` (`Visible library exceeds --limit; historical enrollment was not submitted.`) or when pagination does not advance. Any selection larger than `--limit` SHALL fail with `Selection exceeds --limit; narrow the selection or raise the explicit limit.`

#### Scenario: Library larger than the limit
- **WHEN** 1,500 documents are visible and the operator passes `--limit 1000`
- **THEN** the command fails and no run is saved

### Requirement: Paperless reads use the initialized scope
Selections that read Paperless (`--missing-summary` or `--include-unenrolled`) SHALL require `PPLLM_PAPERLESS_URL` and `PPLLM_PAPERLESS_TOKEN_FILE`, and SHALL fail with `Paperless URL must match the initialized worker scope.` when the URL differs from the checkpoint's. Other selections SHALL read only local state.

#### Scenario: Wrong instance
- **WHEN** the checkpoint was created for `https://paperless.example.com/` and the operator runs `reprocess --all --missing-summary` with `PPLLM_PAPERLESS_URL=https://other.example.com`
- **THEN** the command fails and nothing is submitted

### Requirement: Preview has no side effects
`--preview` SHALL select and print the result (an existing `--request-id` shows that saved run), but SHALL NOT save a request, call the model or write Paperless. Text output SHALL be `Preview: <n> eligible, <m> skipped (<mode>).` followed by one line per skip reason with its count. `--json` output SHALL be an object with `Preview`, `RunId` (null for a preview), `Selected`, `Eligible`, `Skipped`, `Mode` (`notes_only` or `metadata_and_notes`) and `Items` with `DocumentId` and `SkipReason`.

#### Scenario: JSON preview
- **WHEN** the operator runs `reprocess --all --preview --json` with 3 completed and 1 failed job
- **THEN** stdout is one JSON object with `"Preview":true`, `"RunId":null`, `"Selected":4`, `"Eligible":3` and `"Skipped":1`, and the `runs` directory is unchanged

### Requirement: Submission saves an immutable run request
Without `--preview`, the command SHALL save the selection as `runs/<runId>.json`, where the run ID is 32 hexadecimal characters (generated in lowercase, or the caller's `--request-id` as given), and print `Submitted <runId>: <n> eligible, <m> skipped (<mode>).`, the skip counts, `Submission saved. The worker processes it sequentially; you can disconnect.` and the `status --run <runId>` hint. Saved requests SHALL survive restarts. Submission success SHALL NOT imply processing success.

#### Scenario: Submit while the worker runs
- **WHEN** the worker is running and the operator runs `reprocess --all`
- **THEN** the command returns a run ID immediately and the worker processes the run in later cycles

### Requirement: Submission locking and limits
Submission SHALL hold only a short `runs/submission.lock`, never the worker lock. It SHALL fail when 1,000 runs already exist (`Run history capacity reached (1000 runs).`) or the state directory has reached its size cap (`Organizer storage capacity reached.`).

#### Scenario: Run history full
- **WHEN** 1,000 run files exist
- **THEN** submission fails with `Run history capacity reached (1000 runs).`

### Requirement: Idempotent submission with a request ID
`--request-id` SHALL take a 32-character hexadecimal ID chosen by the caller; any other form SHALL fail with `Invalid run ID.` Repeating a submission with the same ID and the same selection options SHALL return the original run without creating another. Reusing the ID with different options SHALL fail with `Request ID was already used with a different selection.`

#### Scenario: Lost response
- **WHEN** a script repeats `reprocess --all --request-id 0123456789abcdef0123456789abcdef` after losing the first response
- **THEN** it receives the same run and item snapshot, and only one run exists

#### Scenario: Same ID, different options
- **WHEN** the same request ID is reused with `--notes-only` added
- **THEN** the command fails with `Request ID was already used with a different selection.`

### Requirement: Selection key
Submissions SHALL be compared by a SHA-256 key over the selection options, with IDs deduplicated and sorted. `--preview` and `--json` SHALL NOT be part of the key.

#### Scenario: Reordered IDs
- **WHEN** a request ID is first used with `--ids 3,1` and repeated with `--ids 1,3`
- **THEN** the repeat returns the original run

### Requirement: Materialization budget
Under the worker lock, each cycle SHALL turn eligible run items into jobs, oldest run first, creating up to `PPLLM_BATCH_SIZE` new jobs per cycle across all runs. Items with a skip reason and items of cancelled runs SHALL be skipped. A run whose instance URL differs from the worker's SHALL fail every cycle (internally `reprocessing_scope_changed`, recorded as `poll_failed`).

#### Scenario: Large run
- **WHEN** a run has 40 eligible items and the batch size is 5
- **THEN** each cycle materializes at most 5 of them

### Requirement: Materialization replaces only the selected completed job
For each item the worker SHALL treat it as done when the current job already has the planned ID or the planned job is in `history/`. It SHALL record `selection_changed` when the current job ID differs from the item's previous job ID, and `not_completed` when the current job is no longer `Completed`. Otherwise it SHALL save the current job to `history/<jobId>.json` and replace it with a new `Pending` job carrying the planned ID, run ID, notes-only flag and submission time.

#### Scenario: Overlapping runs
- **WHEN** two runs both select document 5 from the same completed job
- **THEN** the first run's planned job replaces it, and the second run's item is skipped with `selection_changed`

#### Scenario: Crash after archiving
- **WHEN** the worker crashes after writing the planned job and before saving progress
- **THEN** the next cycle recognizes the planned job and does not create another

### Requirement: Only the worker writes progress
Skip reasons found during materialization SHALL be saved in `runs/<runId>.progress`, written only by the worker. Run request files SHALL never be changed after submission.

#### Scenario: Status during materialization
- **WHEN** an item is skipped with `selection_changed` during a cycle
- **THEN** `status --run` reports it as `skipped` with that reason

### Requirement: Reprocessed jobs start fresh
A materialized job SHALL have no saved intent, so it runs a new inference from the document's current state. It MAY change fields a person edited earlier. It SHALL follow the normal attempt, pause and retry rules.

#### Scenario: Human edit is not protected
- **WHEN** a person edited a document's correspondent and then the document is reprocessed without `--notes-only`
- **THEN** the new proposal may set the correspondent again

### Requirement: Notes-only restriction
For a notes-only job, the worker SHALL validate the full proposal first, then keep only the note: every other field becomes keep, `add_tags` becomes empty and OCR becomes keep. `needs review` SHALL be added only when a note is actually appended. The decision summary SHALL describe the proposal before the restriction.

#### Scenario: Model proposes a date and a note
- **WHEN** a notes-only job's proposal sets the date and a note
- **THEN** only the note is appended, with `needs review`, and the date is unchanged

#### Scenario: Notes-only with an existing summary
- **WHEN** the document already has a generated summary
- **THEN** the outcome is `no_change` and no marker is added

### Requirement: Cancel a run
`runs cancel <runId>` SHALL record the run as cancelled in `runs/<runId>.control` under a short per-run lock and print `Unstarted work cancelled. Started jobs still recover and finish safely. Use runs resume ID to restore unstarted work.` A cancelled run's unstarted items SHALL NOT be materialized or started. A job that already started SHALL keep its identity and saved proposal and finish or recover normally.

#### Scenario: Cancel mid-run
- **WHEN** a run has 2 applied, 1 running and 7 queued items and the operator cancels it
- **THEN** the running job finishes and the 7 queued items become `cancelled`

### Requirement: Resume a run
`runs resume <runId>` SHALL clear the cancellation and print `Unstarted work resumed. Failed jobs still require explicit retry.` Resume SHALL NOT retry failed jobs, and repeating a submission SHALL NOT clear cancellation. Any other `runs` arguments SHALL fail with `Use runs, runs cancel ID, or runs resume ID.`

#### Scenario: Resume
- **WHEN** the operator resumes the cancelled run
- **THEN** its 7 unstarted items become `queued` again

#### Scenario: Failed item stays failed
- **WHEN** a resumed run has one failed item
- **THEN** that item stays `failed` until the operator runs `retry`

### Requirement: Run item states
`status --run <runId>` SHALL report each item as `queued`, `running`, `applied`, `no_change`, `skipped`, `failed`, `blocked` or `cancelled`, with a fixed reason where one applies, `NextAttemptAt`, `UpdatedAt`, the decision summary, token usage and phase. A completed job whose outcome is neither `applied` nor `no_change`, such as `dry_run`, SHALL be `skipped` with the outcome as reason.

#### Scenario: Dry-run job in a run
- **WHEN** a run's job completes with outcome `dry_run`
- **THEN** the item is `skipped` with reason `dry_run`

### Requirement: Blocked items
An item SHALL be `blocked` when its job is `RetryWaiting`, or when it is queued while the worker records a pause; a paused item SHALL carry the pause code as its reason and the checkpoint's `NextRunAt`.

#### Scenario: Run waiting on a pause
- **WHEN** a run has 4 queued items and the worker is paused with `rate_limited`
- **THEN** the items are `blocked` with reason `rate_limited` and the run phase is `waiting`

### Requirement: Run phase
The run phase SHALL be `processing` if any item is running, else `queued` if any is queued, else `waiting` if any is blocked, else `cancelled` if any is cancelled, else `completed`.

#### Scenario: Completed with failures
- **WHEN** every item is applied, unchanged or failed
- **THEN** the phase is `completed` and the failure count is shown

### Requirement: Run status output
Text output SHALL be `<runId> <phase>: <n> selected; <q> queued, <r> running, <a> applied, <u> unchanged, <s> skipped, <f> failed, <b> waiting, <c> cancelled.`, then one line per reason with its count, then `Next attempt: <time>` when set. `--json` SHALL print the full status object. Other arguments SHALL fail with `Use status --run ID [--json] [--watch].`

#### Scenario: JSON for scripts
- **WHEN** the operator runs `status --run <id> --json`
- **THEN** stdout is one JSON object with `RunId`, `Phase`, the counts and `Items`

### Requirement: Watch mode
`--watch` SHALL print the status every 2 seconds until the phase is `completed` or `cancelled`. Stopping the watch SHALL NOT cancel processing.

#### Scenario: Disconnect while watching
- **WHEN** the operator presses Ctrl+C during `status --run <id> --watch`
- **THEN** the watch ends and the run keeps processing

### Requirement: List runs
`runs` with no arguments SHALL print the text status of every run (summary line, reason counts and next attempt), ordered by submission time and then run ID.

#### Scenario: Recover a lost run ID
- **WHEN** the operator lost a submission response
- **THEN** `runs` shows the run with its ID and progress
