# status-and-health Specification

## Purpose

Defines the offline `status` report, the `health` exit code that Compose uses as its health check, and the structured JSON console logs, including what they must never contain.

## Requirements

### Requirement: Status reads local state only
`status` with no further arguments SHALL read the checkpoint and job files in the state directory and print one JSON object, without contacting Paperless or the inference harness. It SHALL NOT include OCR, titles, prompts, proposals or evidence.

#### Scenario: Uninitialized volume
- **WHEN** `status` runs against an empty state volume
- **THEN** it prints `BaselineId` 0, `CursorId` 0, an empty `Jobs` array and `Phase` `waiting`, and exits 0

#### Scenario: No network needed
- **WHEN** `status` runs in a container with `--network none`
- **THEN** it succeeds from local files alone

### Requirement: Status fields
The status object SHALL contain `BaselineId`, `CursorId`, `LastPollAt`, `LastActivityAt`, `NextRunAt`, `PauseReason`, `QueueDepth`, `OldestQueuedAt`, `LastSuccessfulDiscoveryAt`, `LastSuccessfulSyncAt`, `Phase` and `Jobs`. Each job entry SHALL contain `DocumentId`, `JobId`, `State`, `Attempts`, `ErrorCode`, `NextAttemptAt`, `Outcome`, `CreatedAt`, `UpdatedAt`, `CompletedAt`, `InferenceMilliseconds`, `SyncMilliseconds`, `RunId`, `Decisions`, `Usage` and `Phase`.

#### Scenario: Completed job entry
- **WHEN** document 42 completed with `applied`
- **THEN** its entry shows `State` `Completed`, `Outcome` `applied` and `Phase` `completed`

### Requirement: Queue summary fields
`QueueDepth` SHALL count jobs in `Pending` or `RetryWaiting`. `OldestQueuedAt` SHALL be the earliest `CreatedAt` among those jobs. `LastSuccessfulDiscoveryAt` SHALL equal `LastPollAt`. `LastSuccessfulSyncAt` SHALL be the latest `CompletedAt` of any job.

#### Scenario: Two queued jobs
- **WHEN** one job is `Pending` and one is `RetryWaiting`
- **THEN** `QueueDepth` is 2

### Requirement: Phase fields
The global `Phase` SHALL be `paused` when `PauseReason` is set, otherwise the phase of the running job, otherwise `waiting`. A job's phase SHALL be `inference` when it is running without a saved intent, `synchronization` when running with one, and otherwise `completed`, `failed`, `waiting` (for `RetryWaiting`) or `queued` (for `Pending`).

#### Scenario: Job waiting on sync retry
- **WHEN** a job is `Running` and already has a saved intent
- **THEN** its phase and the global phase are `synchronization`

#### Scenario: Paused worker
- **WHEN** the checkpoint records `PauseReason` `rate_limited`
- **THEN** the global `Phase` is `paused`

### Requirement: Health exit code
`health` SHALL exit 0 only when the checkpoint exists, `PauseReason` is empty, and `LastActivityAt` is less than the poll interval plus 15 minutes ago. Otherwise it SHALL exit 1. It SHALL print nothing and SHALL NOT use the network. Compose SHALL run it as the worker health check every 60 seconds with a 10-second timeout, 3 retries and a 60-second start period.

#### Scenario: Fresh activity
- **WHEN** the poll interval is 3600 seconds and the last activity was 50 minutes ago with no pause
- **THEN** `health` exits 0

#### Scenario: Stale activity
- **WHEN** the poll interval is 3600 seconds and the last activity was 76 minutes ago
- **THEN** `health` exits 1

#### Scenario: Recorded pause
- **WHEN** the checkpoint records `PauseReason` `auth_required`
- **THEN** `health` exits 1 regardless of activity time

#### Scenario: Never initialized
- **WHEN** no checkpoint exists
- **THEN** `health` exits 1

### Requirement: Structured console logs
The worker SHALL write each log entry to the console as one compact JSON line with `Timestamp` (UTC, `yyyy-MM-ddTHH:mm:ss.fffZ`), `EventId`, `LogLevel`, `Category`, the rendered `Message`, an `Exception` field only when one was logged, and a `State` object of the named message values. `State` SHALL omit the `{OriginalFormat}` template. Numbers and booleans SHALL stay JSON scalars; every other value SHALL be written as a string, never as a serialized object graph.

#### Scenario: Job completion entry
- **WHEN** a job completes
- **THEN** one JSON line has a `Message` like `Organizer job <id> document 42 completed with applied; inference 812ms sync 95ms` and `State` holds `JobId`, `DocumentId` (number), `Outcome`, `InferenceMilliseconds` and `SyncMilliseconds`

### Requirement: Logs carry identifiers and codes, not document data
Worker logs SHALL contain document IDs, job IDs, attempt numbers, state transitions, fixed error and pause codes, the prompt SHA-256, the policy fingerprint and durations. They SHALL NOT contain OCR, titles, prompts, model output, provider error text or credential values. A failed poll SHALL log only its code (a Paperless error code, `organizer_storage_capacity`, `organizer_job_capacity` or `poll_failed`).

#### Scenario: Provider failure
- **WHEN** inference fails with a provider message that quotes the prompt
- **THEN** the log line records only the job's fixed code, such as `inference_failed`
