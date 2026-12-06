# paperless-access Specification

## Purpose

Defines how the worker talks to the Paperless API: the dedicated token file, URL and redirect rules, bounded GET-only reads, pagination checks, cursor listing, response validation, and the narrow writer's error codes. Code: `src/PaperlessLlm/Paperless` and `Sync/PaperlessWriter.cs`.

## Requirements

### Requirement: Dedicated token from a secret file
The worker SHALL authenticate to Paperless with `Authorization: Token <token>`, reading the token from `PPLLM_PAPERLESS_TOKEN_FILE` for each request. The file SHALL be 1 to 4,096 bytes; after trimming, the token SHALL be non-empty and contain no whitespace or control characters. Otherwise the request SHALL fail with `Invalid Paperless token file.` or `Paperless token file could not be read.` The token SHALL never be logged, printed or passed to the inference bridge.

#### Scenario: Token file with trailing newline
- **WHEN** the secret file contains the token followed by a newline
- **THEN** the newline is trimmed and requests authenticate

#### Scenario: Token with a space inside
- **WHEN** the secret file contains `abc def`
- **THEN** requests fail with `Invalid Paperless token file.`

### Requirement: Instance URL rules
`PPLLM_PAPERLESS_URL` SHALL be an absolute `http` or `https` URL with no user info, query or fragment; otherwise the client SHALL fail with `Paperless URL must be an HTTP(S) instance URL without credentials, query, or fragment.` API calls SHALL go to `<url>/api/…`. Automatic redirects SHALL be disabled so the token cannot follow a redirect to another host.

#### Scenario: Credentials in the URL
- **WHEN** `PPLLM_PAPERLESS_URL=https://user:pass@paperless.example.com`
- **THEN** the command fails with the URL rule message

#### Scenario: Redirect response
- **WHEN** Paperless answers a request with a 302 redirect
- **THEN** the client does not follow it and the request fails with `paperless_http_error`

### Requirement: Read client is GET-only and bounded
The read client SHALL send only GET requests with `Accept: application/json` and user agent `PaperlessLlm/1.0`. Each request SHALL time out after 60 seconds. JSON responses SHALL be at most 8 MiB. List requests SHALL use pages of 100 entries and at most 50 pages per sequence, ordered by `id`.

#### Scenario: Huge response
- **WHEN** a taxonomy page response is 9 MiB
- **THEN** the request fails with `Paperless response exceeded the size limit.` (or the JSON size message) and nothing is parsed

### Requirement: HTTP failures map to fixed codes
A non-success response SHALL fail with a generic message and one code: 401 or 403 as `paperless_authentication_failed`, 429 as `paperless_rate_limited`, 404 as `paperless_not_found`, and any other status as `paperless_http_error`. Timeouts, connection failures, invalid JSON and unreadable responses SHALL fail with code `paperless_error`. Error messages SHALL NOT include the URL, the token or the response body.

#### Scenario: Token revoked
- **WHEN** Paperless returns 401 for the taxonomy request
- **THEN** the error code is `paperless_authentication_failed`, which pauses processing

#### Scenario: Document deleted
- **WHEN** Paperless returns 404 for a job's document
- **THEN** the error code is `paperless_not_found` and the job records `document_not_visible`

### Requirement: Pagination stays on the configured API
Every `next` link SHALL resolve to the configured scheme, host and port and to the same resource path, with no user info or fragment, and SHALL name exactly the next page number; otherwise the request sequence SHALL fail. As the one exception, a plain `http` default-port link SHALL be accepted for an `https` default-port API on the same host, because reverse proxies often advertise HTTP links. Requests SHALL still go to the configured API.

#### Scenario: Proxy advertises http
- **WHEN** the API is `https://paperless.example.com/api/` and `next` is `http://paperless.example.com/api/tags/?page=2`
- **THEN** the client accepts the link and requests page 2 over the configured HTTPS API

#### Scenario: Link to another host
- **WHEN** `next` points to `https://evil.example.net/api/tags/?page=2`
- **THEN** the sequence fails and no request goes to that host

### Requirement: Pagination sanity
A list sequence SHALL fail when an ID repeats, document IDs are not strictly ascending, a non-final page is empty, or more than 50 pages are needed. Taxonomy lists MAY come back in name order.

#### Scenario: Repeated document
- **WHEN** page 2 repeats a document ID from page 1
- **THEN** the sequence fails with `Paperless pagination repeated or misordered a resource.`

### Requirement: Cursor listing by binary search
Listing documents above a cursor ID SHALL request ID-ordered pages and use the reported `count` to binary-search for the first page that contains IDs above the cursor, then return the oldest unseen IDs up to the requested limit. It SHALL NOT rely on an `id__gt` filter. Pages read during the search SHALL be cached and count toward the 50-page limit.

#### Scenario: Large archive
- **WHEN** 4,000 documents exist and the cursor is near the end
- **THEN** discovery reads a handful of pages instead of all 40

### Requirement: Latest document ID
Reading the latest document ID SHALL request one document ordered by `-id` and return its ID, or 0 when no document is visible.

#### Scenario: Empty library
- **WHEN** the token sees no documents
- **THEN** the latest ID is 0

### Requirement: Response validation
Every resource SHALL have a positive integer `id`. A document SHALL have string `title` and `content`, an array of positive tag IDs, and optional `created`, `modified`, `correspondent`, `document_type`, `mime_type` and `original_file_name`. Taxonomy entries SHALL have a string `name`, and a tag's `is_inbox_tag` SHALL be read as a protection flag. A requested document whose returned ID differs SHALL fail. Invalid shapes SHALL fail with a fixed message.

#### Scenario: Wrong document returned
- **WHEN** a request for document 42 returns document 43
- **THEN** the read fails with `Paperless returned a different document.`

### Requirement: Notes collection
When `notes` is present it SHALL be an array of `{id, note}` with unique IDs. A missing `notes` property SHALL mean the notes collection is unavailable, not empty.

#### Scenario: Notes hidden by permissions
- **WHEN** a document response has no `notes` property
- **THEN** its notes are treated as unavailable, and no note can be proposed or appended for it

#### Scenario: Duplicate note IDs
- **WHEN** the `notes` array contains two notes with ID 3
- **THEN** reading the document fails with `Duplicate document note identity.`

### Requirement: Writer error codes
The writer SHALL use the same token file rules and a 60-second timeout. A non-success write SHALL fail with `paperless_authentication_failed` (401 or 403), `paperless_rate_limited` (429) or `paperless_write_unconfirmed` (any other status, timeout or connection error), with a message that tells the operator to reconcile before retrying.

#### Scenario: PATCH times out
- **WHEN** a PATCH gets no response within 60 seconds
- **THEN** it fails with `paperless_write_unconfirmed` and the journal decides on retry whether it was applied
