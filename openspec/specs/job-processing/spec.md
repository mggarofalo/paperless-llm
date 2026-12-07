# job-processing Specification

## Purpose

Defines the life of a job from enrollment to completion: the cycle order, batches and fair ordering, the saved intent, private evidence, pauses for shared-service failures, retry backoff, crash recovery, explicit `retry`, sign-in pause resumption, scheduling between cycles and the state size cap. Code: `src/PaperlessLlm/Organizer/OrganizerWorker.cs`.

## Requirements

### Requirement: Cycles hold the state lock
Every operation that changes jobs (each `worker` cycle, `once`, `retry`, and sign-in pause resumption) SHALL hold an exclusive lock on `organizer.lock` in the state directory while it runs. The `worker` command SHALL release the lock while it waits between cycles. `once` and `retry` SHALL fail and exit 1 without changing state when the lock is held.  Processing within a cycle SHALL be serial: one job at a time.

#### Scenario: Retry while the worker runs
- **WHEN** the worker container is running a cycle and the operator runs `retry 123` against the same state volume
- **THEN** `retry` fails with exit status 1 and job 123 is unchanged

#### Scenario: Two workers on one volume
- **WHEN** a second `worker` starts a cycle while the first holds the lock
- **THEN** the second worker's cycle fails as `poll_failed` and it pauses for one poll interval

### Requirement: Job states
Each job SHALL be in one of `Pending`, `Running`, `RetryWaiting`, `Completed` or `Failed`. A job SHALL be due when it is `Pending`, or `RetryWaiting` with `NextAttemptAt` at or before now. Starting a job SHALL set it to `Running`, add one to `Attempts`, clear `ErrorCode` and set `StartedAt` if unset, and SHALL save it before inference begins. Job files SHALL be replaced atomically.

#### Scenario: Due retry
- **WHEN** a job is `RetryWaiting` with `NextAttemptAt` 2 minutes ago
- **THEN** the next cycle may start it

#### Scenario: Retry not yet due
- **WHEN** a job is `RetryWaiting` with `NextAttemptAt` in 10 minutes
- **THEN** the cycle skips it

### Requirement: Cycle order
Each cycle SHALL, in order: check state size, read the checkpoint, read the Paperless taxonomy and confirm the review tag, initialize if needed, reset interrupted `Running` jobs to `Pending`, run discovery when due, clear the pause reason, materialize manual reprocessing requests, then start up to `PPLLM_BATCH_SIZE` due jobs. A scheduled cycle SHALL do nothing while the checkpoint records a pause whose `NextRunAt` is still in the future.

#### Scenario: Paused worker wakes early
- **WHEN** the checkpoint records `rate_limited` with `NextRunAt` 40 minutes away and a scheduled cycle starts
- **THEN** the cycle returns without reading Paperless or starting jobs

#### Scenario: Batch limit
- **WHEN** 12 jobs are due and `PPLLM_BATCH_SIZE=5`
- **THEN** the cycle starts at most 5 jobs

### Requirement: Fair order between new and manual work
Due jobs SHALL be ordered by `CreatedAt` within two queues: normal jobs and manual reprocessing jobs. The cycle SHALL alternate between the queues, starting with the one recorded in the checkpoint's `ManualNext` flag, and SHALL take from the other queue when one is empty. The flag SHALL persist across cycles.

#### Scenario: Mixed backlog
- **WHEN** 3 normal and 3 manual jobs are due, `ManualNext` is false and the batch size is 4
- **THEN** the cycle starts normal, manual, normal, manual in that order

### Requirement: Inference produces a saved intent once
A job without a saved intent SHALL fetch the current document, build the model request from the prompt file, call the harness once, resolve and validate the reply, and save the validated intent, decision summary, token usage, policy fingerprint, model and inference duration on the job before sync begins. A job with a saved intent SHALL skip inference and go straight to sync, so an interrupted sync never repeats inference. A crash before the intent is saved MAY repeat inference.

#### Scenario: Sync fails after inference
- **WHEN** inference succeeds, the intent is saved and the Paperless PATCH times out
- **THEN** the next attempt reuses the saved intent and makes no model call

#### Scenario: Oversized reply
- **WHEN** the model returns more than 2 MiB of text
- **THEN** the attempt fails with `inference_failed` and the reply is not saved as an intent

### Requirement: Private evidence per attempt
Each inference attempt SHALL write `request.json` (model, instructions, payload, schema, policy fingerprint, source document and taxonomy) and `response.txt` (the raw reply before name resolution) under `evidence/<jobId>/<attempt>-<random>/` in the state directory. Each attempt directory SHALL be created with owner-only permissions (0700) and each file with 0600, inside the 0700 state directory. Evidence SHALL never be logged.

#### Scenario: Evidence permissions
- **WHEN** an attempt writes its evidence on Linux
- **THEN** the attempt directory is mode 0700 and `request.json` is mode 0600

### Requirement: Completion outcomes
A job whose sync succeeds SHALL become `Completed` with `Outcome` set to `applied`, `no_change` or `dry_run`, the post-sync document as `After`, `CompletedAt`, and the sync duration. A completed job SHALL NOT be processed again automatically, whatever later happens to the document, its tags or the prompt.

#### Scenario: Prompt edited after completion
- **WHEN** the operator edits the prompt after document 42 completed
- **THEN** document 42 is not reprocessed unless the operator runs `reprocess`

#### Scenario: Review marker removed
- **WHEN** the operator removes `needs review` from a completed document
- **THEN** no job is created or restarted

### Requirement: Shared-service failures pause the batch
When an attempt fails with a shared-service code, the worker SHALL refund the attempt, set the job to `RetryWaiting` with that `ErrorCode` and `NextAttemptAt` one poll interval away, record the code as the checkpoint `PauseReason`, raise a credential alert for a credential code, and stop the batch.

#### Scenario: Usage limit
- **WHEN** the second job of a batch of 5 hits the harness usage limit
- **THEN** that job keeps its previous attempt count, the remaining 3 jobs are not started, and the checkpoint records `rate_limited`

### Requirement: Shared-service codes
The shared-service codes SHALL be `auth_required` (sign-in missing or expired), `auth_unavailable` (sign-in could not be checked), `paperless_authentication_failed`, `paperless_rate_limited`, `organization_prompt_unreadable_or_invalid` and `rate_limited` (harness rate or usage limit).

#### Scenario: Prompt file broken while running
- **WHEN** the mounted prompt file is replaced with an empty file while the worker runs
- **THEN** the next job pauses with `organization_prompt_unreadable_or_invalid` and consumes no attempt

#### Scenario: Paperless throttling
- **WHEN** Paperless answers 429 while a job reads its document
- **THEN** the batch pauses with `paperless_rate_limited`

### Requirement: Failure codes
Any other failure SHALL save the job with a fixed `ErrorCode`: `sync_conflict` for a sync conflict, `document_not_visible` when a Paperless read returns 404 (a 404 on a write counts as `sync_failed`), `inference_failed` when the job has no saved intent, and `sync_failed` otherwise. A validation failure SHALL discard the saved intent so the next attempt runs inference again. Raw exception text SHALL NOT be stored on the job.

#### Scenario: Document deleted
- **WHEN** the document was deleted after enrollment
- **THEN** the attempt fails with `document_not_visible`

### Requirement: Retry backoff
A sync conflict or `current_taxonomy_not_visible` SHALL fail the job immediately (`Failed`). Otherwise, after the third attempt the job SHALL become `Failed`; before that it SHALL become `RetryWaiting` with `NextAttemptAt` set 1 minute × 2^(attempts − 1) later.

#### Scenario: Invalid model output twice
- **WHEN** the model returns an invalid proposal on attempts 1 and 2
- **THEN** the job waits 1 minute after attempt 1 and 2 minutes after attempt 2, each time with `inference_failed`

#### Scenario: Third failure
- **WHEN** attempt 3 fails with a transport error
- **THEN** the job becomes `Failed` and is not retried automatically

#### Scenario: Concurrent human edit
- **WHEN** sync detects that the document changed since the proposal was made
- **THEN** the job becomes `Failed` with `sync_conflict` on its first attempt

### Requirement: Saved OCR replacement intents stop for inspection
A saved intent that proposes an OCR replacement (from a version before existing-OCR mode) SHALL NOT be synced. The job SHALL fail with `sync_conflict`, keeping its intent and journal for inspection.

#### Scenario: Legacy intent resumes
- **WHEN** a pending job holds a saved intent with OCR action `set`
- **THEN** the job becomes `Failed` with `sync_conflict` and no PATCH is sent

### Requirement: Interrupted jobs recover
At the start of each cycle, every job left `Running` (because the process stopped mid-attempt) SHALL be set back to `Pending`, keeping its attempt count and any saved intent.

#### Scenario: Container killed during sync
- **WHEN** the container stops while a job with a saved intent is `Running`
- **THEN** the next cycle sets it to `Pending` and resumes sync with the same job ID

### Requirement: Explicit retry
`retry <ID>` SHALL require a positive integer document ID (otherwise `Specify a positive enrolled document ID.`), an existing job, and the Paperless settings. It SHALL accept a job in any state and SHALL set it to `Pending`, reset `Attempts` to 0 and clear `ErrorCode` and `NextAttemptAt`, keeping the saved intent and job ID. It SHALL print `Job queued. Start the worker or run once.` and exit 0. It SHALL NOT run setup checks or contact Paperless itself.

#### Scenario: Retry a failed sync
- **WHEN** the worker is stopped and the operator runs `retry 123` for a `Failed` job with a saved intent
- **THEN** the job is `Pending` with 0 attempts and the next cycle syncs the saved intent without inference

#### Scenario: Retry a dry-run job after enabling writes
- **WHEN** a job completed with `dry_run`, the operator sets `PPLLM_DRY_RUN=false` and runs `retry` for it
- **THEN** the next cycle syncs the saved intent and writes to Paperless if the document is unchanged

#### Scenario: Unknown document
- **WHEN** the operator runs `retry 999` and no job exists for 999
- **THEN** the command exits 1

### Requirement: Restart resumes sign-in pauses
After `worker` or `once` startup has confirmed a saved sign-in, the worker SHALL make every `RetryWaiting` job whose `ErrorCode` is `auth_required` or `auth_unavailable` and whose retry is still in the future due now, and SHALL clear a checkpoint pause with either code. It SHALL NOT change attempt counts, other retry timers, or rate-limit and Paperless pauses.

#### Scenario: Re-login and restart
- **WHEN** jobs are paused with `auth_required`, the operator signs in again and restarts the worker
- **THEN** the paused jobs run in the first cycle instead of waiting for the next poll

#### Scenario: Rate limit is not resumed
- **WHEN** the checkpoint pause is `rate_limited` and the worker restarts
- **THEN** the pause and job retry times are unchanged

### Requirement: Scheduling between cycles
After a paused cycle the worker SHALL set `NextRunAt` one poll interval from now. After an unpaused cycle it SHALL set `NextRunAt` to the next discovery time (the last discovery plus one poll interval), brought forward to 1 second from now if any manual run still has queued items, or to the earliest manual retry time if that is sooner.

#### Scenario: Manual backlog drains without hourly waits
- **WHEN** a manual run has 20 queued items and the batch size is 5
- **THEN** the worker runs the next batch about 1 second after the previous one

### Requirement: Early wake on run changes
While waiting between cycles, the worker SHALL check every 2 seconds and wake early when a run request or run control file is added or changed, unless the checkpoint records a pause.

#### Scenario: Submission wakes the worker
- **WHEN** the operator submits a run while the worker waits for the next hourly poll
- **THEN** the worker starts a cycle within a few seconds

### Requirement: Cycle failures are recorded as pauses
When a `worker` cycle fails outside a job and a checkpoint exists, the worker SHALL record `PauseReason` with `NextRunAt` one poll interval away: the Paperless error code (including `review_tag_not_visible`), `organizer_storage_capacity`, `organizer_job_capacity`, or `poll_failed` for anything else. It SHALL raise a credential alert for a credential code.

#### Scenario: Corrupt job file
- **WHEN** a job file in `jobs/` cannot be parsed
- **THEN** every cycle fails and the checkpoint records `poll_failed`

#### Scenario: Paperless unreachable at cycle start
- **WHEN** the taxonomy request fails with `paperless_authentication_failed`
- **THEN** the checkpoint records that code as `PauseReason`, `health` fails, and a credential alert is raised when alerts are configured

### Requirement: State size cap
Before each cycle and before each job, the worker SHALL sum the sizes of all files in the state directory. When the sum reaches `PPLLM_MAX_STATE_MIB`, the cycle SHALL stop with `organizer_storage_capacity`. The cap is soft: one in-flight attempt MAY exceed it. Jobs, evidence and journals SHALL NOT be deleted automatically.

#### Scenario: State volume full
- **WHEN** the state directory holds 2048 MiB and `PPLLM_MAX_STATE_MIB=2048`
- **THEN** the cycle stops with `organizer_storage_capacity` and the checkpoint records it as the pause reason

### Requirement: Once command
`once` SHALL run one cycle as an unscheduled cycle (discovery always runs, a recorded pause does not skip it) and print `{"Completed":<n>,"Failed":<n>,"Initialized":<bool>}`, where `Initialized` is true only when this cycle created the checkpoint.

#### Scenario: First run
- **WHEN** `once` runs against an empty state volume and no documents are newer than the baseline
- **THEN** it prints `{"Completed":0,"Failed":0,"Initialized":true}`

### Requirement: Hidden current taxonomy fails at once
When the document's current correspondent or document type is not visible to the token, the attempt SHALL fail with the fixed `ErrorCode` `current_taxonomy_not_visible` before any model request is sent, and the job SHALL become `Failed` on that attempt. `retry` SHALL queue it again as for any failed job.

#### Scenario: Hidden correspondent
- **WHEN** the document's correspondent is owned by another user and the token cannot see it
- **THEN** the job becomes `Failed` with `current_taxonomy_not_visible` on its first attempt and no model request is sent

### Requirement: Stale taxonomy is read again
The cycle reads the taxonomy once. When a freshly read document refers to a correspondent, document type or tag missing from that read, the worker SHALL read the taxonomy again before building the request, and SHALL treat an object as hidden only if it is still missing.

#### Scenario: Correspondent created during the cycle
- **WHEN** a correspondent is created and assigned to a queued document after the cycle read the taxonomy
- **THEN** the worker reads the taxonomy again and the job proceeds
