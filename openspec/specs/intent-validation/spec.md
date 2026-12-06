# intent-validation Specification

## Purpose

Defines the named output contract the model must follow, how exact taxonomy names resolve to IDs, the diagnostic field decisions, and the deterministic validator rules that decide which proposals may be applied. Validation checks shape and permitted operations; it does not prove factual accuracy.

## Requirements

### Requirement: Named output contract
The model SHALL answer with one JSON object with exactly `schema_version`, `title`, `date`, `correspondent`, `document_type`, `note`, `add_tags`, `ocr`, `uncertainty` and `decisions`. The five fields `title` to `note` SHALL each be `{action, value, evidence}` with action `keep` or `set`. `add_tags` entries SHALL be `{name, evidence}`, `ocr` SHALL be `{action, pages, evidence}`, and evidence and uncertainty SHALL be string arrays.

#### Scenario: Valid no-change reply
- **WHEN** the model returns every field as keep with value null and empty evidence, `add_tags` `[]`, OCR keep with `pages` `[]`, and decisions for all five fields
- **THEN** the reply resolves and validates, and sync reports `no_change`

### Requirement: Taxonomy values are names
In the named contract, `correspondent` and `document_type` values SHALL be exact taxonomy names or null, and tag additions SHALL name tags instead of giving IDs.

#### Scenario: Name in, ID out
- **WHEN** the model sets correspondent `Cedar Market` and the taxonomy lists `Cedar Market` as ID 4
- **THEN** the validated intent sets correspondent ID 4

### Requirement: Duplicate JSON keys are rejected
The worker SHALL reject a reply that repeats a property name in any object, at any depth, with `duplicate_json_property`.

#### Scenario: Two date properties
- **WHEN** the reply contains `"date"` twice
- **THEN** resolution fails with `duplicate_json_property` and the attempt fails with `inference_failed`

### Requirement: Names resolve to exactly one existing ID
The worker SHALL resolve each correspondent, document type and added tag name to an ID by exact, case-sensitive comparison with the visible taxonomy of that kind. A name with no match or with more than one match SHALL fail with `taxonomy_name_unknown_or_ambiguous`. A non-string name SHALL fail with `taxonomy_name_required`. A tag entry with any property other than `name` and `evidence` SHALL fail with `named_tag_fields_invalid`. The worker SHALL NOT repair, trim or guess names.

#### Scenario: Case differs
- **WHEN** the model proposes correspondent `cedar market` and the taxonomy has only `Cedar Market`
- **THEN** resolution fails with `taxonomy_name_unknown_or_ambiguous`

#### Scenario: Two tags share a name
- **WHEN** two visible tags are both named `Utilities` and the model adds `Utilities`
- **THEN** resolution fails with `taxonomy_name_unknown_or_ambiguous`

#### Scenario: Numeric ID instead of a name
- **WHEN** the model sets correspondent value `7`
- **THEN** resolution fails with `taxonomy_name_required`

### Requirement: Field decisions shape
When the reply has `decisions`, it SHALL be an object with exactly the keys `title`, `date`, `correspondent`, `document_type` and `note`, each one of `unchanged`, `uncertain`, `policy`, `not_applicable` or `change`; otherwise resolution SHALL fail with `invalid_field_decisions` or `invalid_field_decision`. A field's decision SHALL be `change` exactly when its action is `set`, or resolution SHALL fail with `field_decision_action_mismatch`.

#### Scenario: Set without change
- **WHEN** the reply sets `date` but declares `"date": "unchanged"`
- **THEN** resolution fails with `field_decision_action_mismatch`

#### Scenario: Missing key
- **WHEN** `decisions` has no `note` key
- **THEN** resolution fails with `invalid_field_decisions`

### Requirement: Field decisions are diagnostics only
A reply without `decisions`, from an older or custom prompt, SHALL still be accepted, with decision categories reported as null. The worker SHALL remove `decisions` before validation and sync, so decisions never change what is written or the journal identity.

#### Scenario: Legacy prompt
- **WHEN** a custom prompt produces a reply with no `decisions`
- **THEN** the reply is accepted and the job's `Decisions.Fields` is null

### Requirement: Decision summary on the job
After validation the worker SHALL store on the job a decision summary with `KeptFields` (keep actions among title, date, correspondent, document type and note), `ProposedFields` (set actions among them), `UncertaintyCount` (entries in `uncertainty`) and `Fields` (the decision categories, or null). The model's uncertainty text SHALL stay in private evidence and SHALL NOT be exposed through status.

#### Scenario: One change with one doubt
- **WHEN** the model sets only `date` and lists one uncertainty
- **THEN** the job's summary has `ProposedFields` 1, `KeptFields` 4 and `UncertaintyCount` 1

### Requirement: Validator size and version rules
The validator SHALL reject a proposal over 4 MiB (`intent_too_large`), unparseable JSON or nesting deeper than 16 (`invalid_intent_json`), and a `schema_version` other than `"1"` or `"2"` (`unsupported_intent_version`). Version 2 SHALL require `note` and version 1 SHALL forbid it.

#### Scenario: Unknown version
- **WHEN** the proposal has `schema_version` `"3"`
- **THEN** validation fails with `unsupported_intent_version`

### Requirement: Validator shape rules
The validator SHALL reject missing, extra or repeated properties in any object (`invalid_intent_fields`); an action other than `keep` or `set` (`invalid_intent_action`); an array with more than 100 entries, or more than 10 OCR pages (`invalid_intent_array`); and an evidence or uncertainty string that is blank or longer than 4,096 characters (`invalid_intent_text`).

#### Scenario: Unknown property
- **WHEN** the resolved proposal includes a `storage_path` property
- **THEN** validation fails with `invalid_intent_fields`

#### Scenario: Blank evidence
- **WHEN** a set field's evidence array holds `"  "`
- **THEN** validation fails with `invalid_intent_text`

### Requirement: Keep and set semantics
`keep` SHALL require a null value (`keep_requires_null`) and SHALL never clear a field. `set` SHALL require at least one evidence string (`field_evidence_required`). A title SHALL be non-blank and at most 128 characters. A date SHALL be a real calendar date written `YYYY-MM-DD` (`invalid_date`). A correspondent or document type SHALL be the positive ID of a visible entity of that kind (`unknown_taxonomy_id`). There SHALL be no action that clears or deletes a field.

#### Scenario: Keep with a value
- **WHEN** the proposal keeps `title` but supplies a value
- **THEN** validation fails with `keep_requires_null`

#### Scenario: Impossible date
- **WHEN** the proposal sets date `2026-02-30`
- **THEN** validation fails with `invalid_date`

#### Scenario: Set without evidence
- **WHEN** the proposal sets the correspondent with an empty evidence array
- **THEN** validation fails with `field_evidence_required`

### Requirement: Tag additions are additive
Each tag addition SHALL name a visible tag (`unknown_tag`), carry at least one evidence string, and SHALL be rejected when it repeats in the list or is already on the document (`duplicate_tag_addition`). The contract SHALL have no tag removal.

#### Scenario: Tag already present
- **WHEN** the document already has tag `receipts` and the proposal adds `receipts`
- **THEN** validation fails with `duplicate_tag_addition`

### Requirement: Protected tags cannot be added
A tag addition SHALL be rejected with `protected_tag` when the tag is protected. A protected tag SHALL be any tag Paperless marks as an inbox tag, or any tag whose name, ignoring letter case and with runs of whitespace collapsed, is one of `needs review`, `inbox`, `receipt to log`, `hsa reimbursed`, `hsa unreimbursed`, `expense`, `sweetgum` or `wallingford`.

#### Scenario: Model adds the review marker
- **WHEN** the proposal adds `needs review`
- **THEN** validation fails with `protected_tag`

#### Scenario: Spacing and case variant
- **WHEN** a tag is named `Receipt  To Log` and the proposal adds it
- **THEN** validation fails with `protected_tag`

### Requirement: OCR must be kept
With existing OCR there are no page images, so the validator SHALL reject an OCR `set` with `incomplete_ocr_pages`, and an OCR `keep` with any pages with `keep_ocr_requires_empty_pages`.

#### Scenario: Model rewrites OCR
- **WHEN** the proposal sets OCR with one page of text
- **THEN** validation fails with `incomplete_ocr_pages`

### Requirement: Taxonomy sanity
The validator SHALL reject a taxonomy with a non-positive ID, a blank name or a repeated ID within one kind, with `invalid_taxonomy`.

#### Scenario: Repeated tag ID
- **WHEN** Paperless returns two tags with ID 5
- **THEN** validation fails with `invalid_taxonomy`

### Requirement: A validation failure retries inference
A proposal that fails resolution or validation SHALL NOT be saved as the job's intent. The attempt SHALL fail with `inference_failed` and follow the normal retry backoff, so a later attempt makes a fresh model call.

#### Scenario: Protected tag on attempt 1
- **WHEN** attempt 1 returns a proposal that adds `inbox`
- **THEN** the job is `RetryWaiting` with `inference_failed`, and attempt 2 runs inference again
