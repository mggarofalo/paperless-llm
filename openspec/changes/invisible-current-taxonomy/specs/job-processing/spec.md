## ADDED Requirements

### Requirement: Hidden current taxonomy fails at once
When the document's current correspondent or document type is not visible to the token, the attempt SHALL fail with the fixed `ErrorCode` `current_taxonomy_not_visible` before any model request is sent, and the job SHALL become `Failed` on that attempt. `retry` SHALL queue it again as for any failed job.

#### Scenario: Hidden correspondent
- **WHEN** the document's correspondent is owned by another user and the token cannot see it
- **THEN** the job becomes `Failed` with `current_taxonomy_not_visible` on its first attempt and no model request is sent

## MODIFIED Requirements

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
