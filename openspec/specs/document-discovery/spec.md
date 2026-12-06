# document-discovery Specification

## Purpose

Defines how the worker decides which Paperless documents to organize: the baseline recorded on the first cycle, the optional bounded backfill, rotating discovery above the baseline, the one-job-per-document rule and the fixed instance scope of a state volume.

## Requirements

### Requirement: First cycle records a baseline
When the state directory has no checkpoint, the first processing cycle SHALL record the highest document ID visible to the token as the baseline, or 0 when none are visible. Documents at or below the baseline SHALL NOT be enrolled by discovery. The baseline and the initial backfill set SHALL be saved to `organizer-bootstrap.json` before any job is enrolled, so a crash during initialization keeps the same baseline on the next attempt.

#### Scenario: Existing library
- **WHEN** the first cycle runs and the highest visible document ID is 812
- **THEN** the checkpoint records baseline 812 and documents 1 to 812 are not enrolled

#### Scenario: Crash during initialization
- **WHEN** the worker crashes after saving the bootstrap file and before saving the checkpoint, and documents 813 and 814 arrive before the restart
- **THEN** the restart keeps baseline 812, and discovery enrolls 813 and 814 as new documents

### Requirement: Bounded initial backfill
When `PPLLM_BACKFILL_LIMIT` is greater than 0 at initialization, the worker SHALL enroll that many of the oldest visible documents (lowest IDs) that are at or below the baseline. Changing `PPLLM_BACKFILL_LIMIT` after the checkpoint exists SHALL NOT enroll more history.

#### Scenario: Backfill of three
- **WHEN** the library holds documents 1 to 500 and the first cycle runs with `PPLLM_BACKFILL_LIMIT=3`
- **THEN** jobs exist for documents 1, 2 and 3, and the baseline is 500

#### Scenario: Raising the limit later
- **WHEN** the operator raises `PPLLM_BACKFILL_LIMIT` from 0 to 50 after initialization
- **THEN** no historical document is enrolled

### Requirement: Discovery enrolls documents above the cursor
Each discovery pass SHALL list up to 100 visible documents with IDs above the stored cursor, in ascending ID order, and SHALL enroll every listed document whose ID is above the baseline. The cursor SHALL advance to the highest enrolled ID. Enrollment SHALL NOT depend on tags, the review marker or modified timestamps.

#### Scenario: New uploads
- **WHEN** documents 813 and 814 become visible after baseline 812
- **THEN** the next discovery pass enrolls a pending job for each

#### Scenario: Tag state is ignored
- **WHEN** a new document above the baseline already carries `needs review`
- **THEN** it is still enrolled

### Requirement: Rotating discovery catches late-visible documents
When a discovery pass lists fewer than 100 documents, the worker SHALL reset the cursor to the baseline, so the next pass scans all IDs above the baseline again. A document above the baseline that becomes visible later, for example after a permission change, SHALL be enrolled on a later pass. Already enrolled documents SHALL be skipped.

#### Scenario: Permission granted later
- **WHEN** document 820 was invisible during earlier passes and becomes visible after documents up to 830 were enrolled
- **THEN** a later pass enrolls document 820

#### Scenario: Large backlog
- **WHEN** 250 new documents are above the cursor
- **THEN** each pass enrolls 100 and advances the cursor, and the pass that lists fewer than 100 resets the cursor to the baseline

### Requirement: Discovery runs on its own schedule
A scheduled cycle of the `worker` command, including its first cycle after a restart, SHALL run discovery only when no discovery has run yet or the last one is at least one poll interval old. `once` SHALL always run discovery. A successful pass SHALL record `LastPollAt` and `LastActivityAt` and clear any pause.

#### Scenario: Restart soon after a poll
- **WHEN** the worker restarts 5 minutes after the last discovery, with a 3600-second interval
- **THEN** its first cycle processes due jobs without running discovery

#### Scenario: Manual backlog cycle
- **WHEN** a manual run causes a scheduled cycle 10 minutes after the last discovery, with a 3600-second interval
- **THEN** that cycle processes jobs without running discovery

### Requirement: One job per document and a job cap
The worker SHALL keep at most one current job per document ID, stored as `jobs/<documentId>.json`. Enrolling a document that already has a job SHALL do nothing. When 10,000 jobs exist, enrolling another SHALL fail the cycle with `organizer_job_capacity`, which pauses processing until the operator addresses capacity.

#### Scenario: Job cap reached
- **WHEN** 10,000 jobs exist and discovery finds a new document
- **THEN** the cycle stops with `organizer_job_capacity` and the checkpoint records it as the pause reason

### Requirement: Checkpoint scope is fixed
The checkpoint SHALL record the Paperless instance URL it was created for. A cycle SHALL fail (internally `organizer_scope_changed_or_invalid`, recorded by the worker as `poll_failed`) when the configured URL differs, the checkpoint version is not 1 or 2, or the cursor is below the baseline. A state directory that holds a legacy `checkpoint.json` SHALL fail the same way (internally `legacy_review_state_use_new_organizer_directory`).

#### Scenario: Instance URL changed
- **WHEN** `PPLLM_PAPERLESS_URL` changes from `https://paperless.example.com/` to `https://docs.example.com/` against the same state volume
- **THEN** every cycle fails, the checkpoint records `poll_failed`, and nothing is enrolled

#### Scenario: v0.1.0 state volume
- **WHEN** the state directory contains `checkpoint.json` from v0.1.0
- **THEN** every cycle fails before reading Paperless and nothing is enrolled
