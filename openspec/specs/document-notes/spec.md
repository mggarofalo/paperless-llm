# document-notes Specification

## Purpose

Defines the optional AI-generated summary note: what a valid note proposal looks like, how it must quote existing OCR, the fixed heading and one-summary rule, and the append-only, journaled write that never posts a note twice.

## Requirements

### Requirement: Note proposal shape
A version-2 proposal's `note` SHALL be an object with exactly `action`, `value` and `evidence` (`invalid_note_fields`). `keep` SHALL have a null value and an empty evidence array (`invalid_note_keep`). `set` SHALL have a non-blank string value of at most 1,200 characters with no control characters, including line breaks (`invalid_note_text`), and 1 to 20 evidence strings (`note_evidence_required`, `invalid_note_evidence`). Any other action SHALL fail with `invalid_note_action`.

#### Scenario: Two paragraphs
- **WHEN** the proposed note value contains a line break
- **THEN** validation fails with `invalid_note_text`

#### Scenario: Too long
- **WHEN** the proposed note value is 1,201 characters
- **THEN** validation fails with `invalid_note_text`

#### Scenario: Keep with evidence
- **WHEN** the note action is keep and evidence lists one quote
- **THEN** validation fails with `invalid_note_keep`

### Requirement: Note evidence quotes existing OCR
Each note evidence string SHALL be non-blank, at most 4,096 characters, and an exact, case-sensitive substring of the document's current OCR content; otherwise validation SHALL fail with `note_evidence_not_in_ocr`. This check proves grounding of the quotes only, not the accuracy of the summary.

#### Scenario: Paraphrased quote
- **WHEN** the OCR says `TOTAL $15.99` and the evidence says `total was $15.99`
- **THEN** validation fails with `note_evidence_not_in_ocr`

### Requirement: Notes need full context
A note `set` SHALL fail with `note_context_missing` when Paperless did not return the document's notes collection, and with `note_source_truncated` when the OCR is longer than 120,000 characters. A note `set` SHALL also require OCR `keep` (`note_requires_existing_ocr`).

#### Scenario: Notes permission missing
- **WHEN** the service account lacks View Notes, so the document has no notes collection, and the model sets a note
- **THEN** validation fails with `note_context_missing`

### Requirement: Generated heading and one summary per document
The worker SHALL write a proposed note as the fixed heading `AI-generated document summary (Paperless LLM)`, a line break, and the trimmed proposed text. A document that already has any note starting with that heading SHALL get no new summary, even when the model proposes one and even on explicit reprocessing. A skipped note with no metadata change SHALL be a `no_change` outcome and SHALL NOT add `needs review`.

#### Scenario: First summary
- **WHEN** a document has no generated summary and the validated proposal sets a note
- **THEN** sync appends `AI-generated document summary (Paperless LLM)\n<text>` and adds `needs review`

#### Scenario: Summary already present
- **WHEN** a document already has a note starting with the heading and the model proposes a different summary with no metadata changes
- **THEN** sync reports `no_change`, adds no note and does not add `needs review`

#### Scenario: Heading removed by a person
- **WHEN** the operator edits the summary so it no longer starts with the heading, then reprocesses the document
- **THEN** a new summary may be appended

### Requirement: Notes are append-only
The worker SHALL only add notes through `POST /api/documents/<id>/notes/`. It SHALL never edit or delete a note. The writer SHALL refuse a note that does not start with the heading and a line break, whose body is blank, or whose length exceeds the heading plus one plus 1,200 characters.

#### Scenario: Writer guard
- **WHEN** code asks the writer to post a note without the heading
- **THEN** the writer refuses before sending any request

### Requirement: Note attempts are journaled before sending
Because the Notes API has no idempotency key, sync SHALL first verify the metadata and review marker and record the operation as `metadata_verified`, then record `NoteAttempted` in the journal before sending the POST. After the POST it SHALL read the document back and require a note with exactly the generated text (`sync_note_readback_mismatch`).

#### Scenario: Normal note write
- **WHEN** a proposal adds a note and the POST succeeds
- **THEN** the journal moves from `pending` to `metadata_verified` with `NoteAttempted` true, and then to `verified`

### Requirement: An uncertain note is never posted twice
On a later attempt, an exact matching note SHALL complete the operation without another POST. An attempted note that is still absent SHALL stop with `sync_note_write_unconfirmed` and SHALL NOT be posted again, because the first request may still be in flight.

#### Scenario: Lost response, note exists
- **WHEN** the POST response is lost but the note was saved, and the job is retried
- **THEN** sync finds the exact note, marks the journal `verified` and reports `applied` without posting

#### Scenario: Lost response, note absent
- **WHEN** the journal records `NoteAttempted` and the document has no matching note on retry
- **THEN** sync stops with `sync_note_write_unconfirmed`, the job fails with `sync_conflict`, and no second POST is sent

### Requirement: Note source checks
Before posting, sync SHALL fail with `sync_note_source_changed` when the document's OCR content or notes changed since the proposal, or when the document changed since metadata was verified, and with `sync_note_context_missing` when the notes collection is no longer returned. These failures SHALL be sync conflicts, so the job fails with `sync_conflict`.

#### Scenario: Someone adds a note meanwhile
- **WHEN** a person adds a note to the document between the metadata PATCH and the note POST
- **THEN** the job fails with `sync_conflict` and no note is posted

### Requirement: Dry run never posts notes
In dry run the worker SHALL NOT post a note and SHALL NOT mark an absent attempted note as complete. It SHALL report `dry_run` instead.

#### Scenario: Dry run with a proposed note
- **WHEN** `PPLLM_DRY_RUN=true` and the validated proposal sets a note
- **THEN** no request is sent and the outcome is `dry_run`

### Requirement: Old saved intents get no notes
A saved version-1 intent or journal SHALL resume without a note. Notes SHALL never be added retroactively to completed jobs.

#### Scenario: v1 intent resumes
- **WHEN** a pending job holds a version-1 intent saved before notes existed
- **THEN** sync applies its metadata and posts no note
