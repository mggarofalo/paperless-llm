# document-sync Specification

## Purpose

Defines how a validated intent becomes a Paperless change: revalidation against current state, the minimal PATCH, the `needs review` marker, the write-ahead operation journal, read-back verification, conflict handling and dry run. Code: `src/PaperlessLlm/Sync`.

## Requirements

### Requirement: Revalidate against current state before writing
Before preparing a write, sync SHALL read the current taxonomy and validate the saved intent against it, then read the current document. When the document's revision hash or notes differ from the source the proposal was made from, sync SHALL stop with `stale_source`.

#### Scenario: Human edit after inference
- **WHEN** a person changes the document's title between inference and sync
- **THEN** sync stops with `stale_source`, the job fails with `sync_conflict` and nothing is written

#### Scenario: Correspondent deleted meanwhile
- **WHEN** the proposed correspondent was deleted from Paperless before sync
- **THEN** validation fails, the saved intent is discarded and the attempt fails with `inference_failed`

### Requirement: Document revision hash
The revision hash SHALL be the SHA-256 of the document's ID, title, content, created and modified timestamps, correspondent, document type, sorted tags, MIME type and original file name. Notes SHALL be compared separately by ID and text, so jobs saved before notes existed keep their hash.

#### Scenario: Modified timestamp changes
- **WHEN** Paperless updates a document's `modified` timestamp without other visible changes
- **THEN** its revision hash changes and a pending proposal for it is treated as stale

### Requirement: Minimal patch
Sync SHALL build a patch with only the fields whose proposed value differs from the current value: `title`; `created` (compared with the first 10 characters of the current created date); `correspondent`; `document_type`; and `tags` as the sorted union of current tags and additions. Fields with action `keep` SHALL be left out. The model output SHALL never be sent to Paperless directly.

#### Scenario: Proposed date equals current date
- **WHEN** the document is created `2026-04-02T00:00:00-04:00` and the proposal sets date `2026-04-02`
- **THEN** the patch does not include `created`

#### Scenario: Tag addition
- **WHEN** the document has tags 3 and 9 and the proposal adds tag 5
- **THEN** the patch sets `tags` to `[3, 5, 9]` plus the review marker

### Requirement: No-op never adds the review marker
When the patch is empty and no note will be added, sync SHALL report `no_change`, SHALL NOT write a journal and SHALL NOT add `needs review`.

#### Scenario: Correct metadata
- **WHEN** every set value already matches the document and no note is proposed
- **THEN** the outcome is `no_change` and no request changes the document

### Requirement: Review marker joins the same PATCH
When anything will change, sync SHALL add the review tag's ID to the patch's tag list in the same PATCH as the metadata. The review tag SHALL be the one visible tag whose name matches `PPLLM_TAG` ignoring case; otherwise the proposal fails with `review_tag_missing_or_ambiguous`, which discards the saved intent and records `inference_failed`. Sync SHALL never remove the marker or any other tag.

#### Scenario: Marker already present
- **WHEN** the document already has `needs review` and the proposal changes the date
- **THEN** the patch sets `created` and a tag list that still contains the marker once

#### Scenario: Note only
- **WHEN** the only change is a new summary note
- **THEN** the patch adds `needs review` before the note is posted

### Requirement: Write-ahead operation journal
Before the first PATCH for a job, sync SHALL write a private journal at `<audit>/operations/<jobId>.json` with the job ID, the before-state document, the validated intent, the patch, the planned note, status `pending` and a creation time. Journals SHALL be replaced atomically and SHALL be private (0600 files in a 0700 directory). One sync per job SHALL run at a time, guarded by `<jobId>.lock`. A job ID SHALL be 1 to 160 ASCII letters, digits, hyphens or underscores.

#### Scenario: Journal before write
- **WHEN** sync is about to send its first PATCH for job `3f2a…`
- **THEN** `/data/audit/operations/3f2a….json` already exists with status `pending`

### Requirement: Journal identity is checked on retry
When a journal exists, sync SHALL check that it belongs to the same job, document, source and intent; a mismatch (`sync_job_identity_mismatch`, `sync_intent_identity_mismatch`, `sync_note_identity_mismatch` or `invalid_note_journal`) SHALL fail the attempt as `sync_failed` and retry with backoff. A `verified` journal SHALL return `applied` without writing.

#### Scenario: Already verified
- **WHEN** a job is retried after its journal was marked `verified`
- **THEN** sync reports `applied` and sends no request that changes the document

### Requirement: Retry reconciles an uncertain write
For a `pending` journal, sync SHALL read the document. When it already matches the patch, sync SHALL treat the write as committed and send no PATCH. When it still equals the before-state, sync SHALL replay the PATCH. Otherwise it SHALL stop with a sync conflict.

#### Scenario: PATCH timed out but committed
- **WHEN** the PATCH times out, Paperless had applied it, and the job is retried
- **THEN** sync sees the intended state, marks the journal `verified` and reports `applied` without a second PATCH

#### Scenario: Replay after a person edited the document
- **WHEN** the journal is `pending`, the patch is not present, and a person has since changed the document
- **THEN** sync stops with a conflict and the job fails with `sync_conflict`

### Requirement: Checks immediately before PATCH
Just before sending a PATCH, sync SHALL re-read the taxonomy and revalidate the intent (`sync_taxonomy_changed`), confirm the review tag still resolves to the ID in the patch (`sync_review_tag_changed`), and re-read the document to confirm it still equals the before-state (`sync_conflict`). These are separate requests, not an atomic compare-and-swap; an edit in the gap can still race.

#### Scenario: Tag deleted while paused
- **WHEN** a pending journal's added tag was deleted before replay
- **THEN** sync stops with `sync_taxonomy_changed` and no PATCH is sent

### Requirement: Read-back verification
After each PATCH, sync SHALL read the document and require every patched field to match (`sync_readback_mismatch`). Only then SHALL it record the journal as `verified` with the after-state (or `metadata_verified` when a note follows) and report `applied`. A successful HTTP response alone SHALL NOT count as proof.

#### Scenario: Paperless ignores a field
- **WHEN** Paperless accepts the PATCH but the read-back shows the old document type
- **THEN** sync stops with `sync_readback_mismatch` and the job fails with `sync_conflict`

### Requirement: Conflict reasons map to one job code
Every sync conflict reason (`stale_source`, `sync_conflict`, `sync_taxonomy_changed`, `sync_review_tag_changed`, `sync_readback_mismatch`, the note conflicts and `legacy_ocr_intent_requires_inspection`) SHALL fail the job immediately with `ErrorCode` `sync_conflict`, keeping the saved intent and journal. Other sync errors, such as `paperless_write_unconfirmed`, SHALL record `sync_failed` and retry with backoff.

#### Scenario: Write connection drops
- **WHEN** the PATCH connection is reset before a response
- **THEN** the job records `sync_failed` and keeps its saved intent

### Requirement: Rejected writes pause the batch
A PATCH or note POST rejected with 401 or 403 SHALL pause the batch as `paperless_authentication_failed`, and one rejected with 429 as `paperless_rate_limited`, without consuming the attempt.

#### Scenario: Token loses change permission
- **WHEN** Paperless answers the PATCH with 403
- **THEN** the batch pauses with `paperless_authentication_failed` and the job keeps its attempt count and saved intent

### Requirement: Dry run writes nothing
With `PPLLM_DRY_RUN=true`, sync SHALL validate the proposal and compute the patch, then report `dry_run` without sending a PATCH or note and without writing a new journal. The job SHALL complete with outcome `dry_run`. Switching dry run off SHALL NOT replay it automatically; only an explicit `retry` or `reprocess` does.

#### Scenario: Dry run with a change
- **WHEN** dry run is on and the proposal changes the correspondent
- **THEN** the job completes with `dry_run` and Paperless is unchanged

### Requirement: Fields the worker can write
The Paperless writer SHALL accept only `title`, `created`, `correspondent`, `document_type`, `tags` and `content` in a PATCH to `/api/documents/<id>/`, and SHALL refuse an empty patch or a non-positive ID. The worker SHALL never delete documents, remove tags, clear fields, create taxonomy, or change ownership, permissions, storage paths, custom fields or files.

#### Scenario: Unexpected field
- **WHEN** code asks the writer to patch `owner`
- **THEN** the writer refuses before sending any request
