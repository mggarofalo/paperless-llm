## MODIFIED Requirements

### Requirement: Document evidence fields
`document` SHALL contain `id`; `title` cut to 512 characters; `content` (the existing Paperless OCR) cut to 120,000 characters; `content_truncated`; `notes_available`; `has_generated_summary`; `created`; and the current `correspondent`, `document_type` and `tags` as exact names. A current tag that is not in the visible taxonomy SHALL be left out of `tags`. A current correspondent or document type that is not in the visible taxonomy SHALL fail the request with `current_taxonomy_not_visible`.

#### Scenario: Long OCR
- **WHEN** a document's content is 150,000 characters
- **THEN** the payload carries the first 120,000 characters and `content_truncated` is true

#### Scenario: Current tags as names
- **WHEN** the document has tag IDs 2 and 3, named `inbox` and `receipts`
- **THEN** `document.tags` is `["inbox", "receipts"]`

#### Scenario: Current tag not visible to the token
- **WHEN** the document carries tag IDs 3 and 7, tag 3 is `receipts` and tag 7 is not in the visible taxonomy
- **THEN** `document.tags` is `["receipts"]` and the request is built

#### Scenario: Current correspondent not visible to the token
- **WHEN** the document's correspondent or document type is not in the visible taxonomy
- **THEN** the request is not built and the attempt fails with `current_taxonomy_not_visible`
