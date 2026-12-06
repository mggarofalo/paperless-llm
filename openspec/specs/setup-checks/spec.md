# setup-checks Specification

## Purpose

Defines the read-only checks an operator runs before leaving the worker unattended (`check`, `probe`, `probe organization`, `models`) and the same checks that `worker` and `once` run at startup. None of them writes to Paperless.

## Requirements

### Requirement: Check command verifies read access without writing
`check` SHALL, in order: read the prompt file, confirm the harness has a saved sign-in, read the Paperless taxonomy, confirm the review tag, confirm `PPLLM_MODEL` is in the harness catalog, and read the latest visible document ID. It SHALL make no Paperless writes and no inference request, and SHALL NOT send operator alerts.

#### Scenario: No saved sign-in
- **WHEN** the harness reports no saved sign-in
- **THEN** `check` fails with `Sign in to ChatGPT with auth login before starting the worker.` (or `Claude` for the claude harness) and exits 1

### Requirement: Check command output
On success `check` SHALL print one JSON object with `Harness`, `SavedAuth` (`true`), `VisibleLatestDocumentId` and a `Note` saying change permission is not proven, then exit 0.

#### Scenario: Healthy deployment
- **WHEN** the prompt is valid, sign-in is saved, the review tag is visible once and the model is listed
- **THEN** `check` prints `{"Harness":"codex","SavedAuth":true,"VisibleLatestDocumentId":<id>,"Note":...}` and exits 0

### Requirement: Review tag must resolve to exactly one visible tag
Setup SHALL compare `PPLLM_TAG` with visible tag names, ignoring letter case. No match SHALL fail with code `review_tag_not_visible` and a message telling the operator to fix permissions on the existing tag rather than create a duplicate. More than one match SHALL fail with code `review_tag_ambiguous`. The worker SHALL never create the tag.

#### Scenario: Tag not shared with the service account
- **WHEN** the token cannot see any tag named `needs review`
- **THEN** setup fails with `review_tag_not_visible` and exits 1

#### Scenario: Case-insensitive match
- **WHEN** the only visible tag is `Needs Review` and `PPLLM_TAG` is `needs review`
- **THEN** the review tag check passes

### Requirement: Model must be in the harness catalog
Setup SHALL fail with `PPLLM_MODEL is absent from the <harness> harness catalog. Run models to list it.` and exit 1 when the configured model is not in the harness catalog. The worker SHALL NOT fall back to another model.

#### Scenario: Codex model left set after switching to Claude
- **WHEN** `PPLLM_HARNESS=claude` and `PPLLM_MODEL=gpt-6-sol`
- **THEN** setup fails with `PPLLM_MODEL is absent from the claude harness catalog. Run models to list it.`

### Requirement: Worker and once run setup checks first
`worker` and `once` SHALL run the same checks as `check`, except reading the latest document ID, before they initialize discovery or process jobs. A failed check SHALL exit 1 before any job state changes. After the checks pass, startup SHALL resume jobs paused for sign-in (see `job-processing`).

#### Scenario: Prompt file missing at startup
- **WHEN** `PPLLM_PROMPT_FILE` names a file that does not exist and the operator starts `worker`
- **THEN** the command fails with `organization_prompt_unreadable_or_invalid` and exits 1

### Requirement: Startup checks drive credential alerts
When alerts are configured, a credential failure during the `worker` or `once` startup checks SHALL raise the matching credential alert, and a successful taxonomy read SHALL resolve an outstanding `paperless_authentication_failed` alert.

#### Scenario: Expired sign-in at startup with alerts on
- **WHEN** `PPLLM_NTFY_URL` is set and the harness reports no saved sign-in at `worker` startup
- **THEN** an `auth_required` alert is sent once and the command exits 1

### Requirement: Transport probe
`probe` SHALL send one synthetic request through the real runner: a one-pixel PNG image, the instruction to return only JSON, and a schema that requires exactly `{"ready": boolean}`. It SHALL NOT contact Paperless.

#### Scenario: Probe passes
- **WHEN** the model replies `{"ready":true}`
- **THEN** the command prints `Synthetic JSON/image transport probe passed. This does not measure OCR accuracy. No Paperless documents were accessed.` and exits 0

### Requirement: Transport probe acceptance
The probe SHALL pass only when the reply is an object with exactly one property, `ready`, equal to `true`. Any other reply SHALL fail with `Synthetic probe returned an invalid result.` and exit 1.

#### Scenario: Extra property
- **WHEN** the model replies `{"ready":true,"note":"ok"}`
- **THEN** the probe fails with `Synthetic probe returned an invalid result.`

### Requirement: Organization probe input
`probe organization` SHALL run the configured prompt file and model through the real runner on a synthetic Cedar Market receipt whose OCR includes `Transaction date: 2026-04-02` and `TOTAL $15.99`. The synthetic taxonomy SHALL hold tags `receipts` (ID 1) and inbox tag `inbox` (ID 2), correspondent `Cedar Market` (ID 1) and document type `Receipt` (ID 1). It SHALL make no Paperless requests.

#### Scenario: No Paperless settings needed
- **WHEN** `PPLLM_PAPERLESS_URL` is unset and the operator runs `probe organization`
- **THEN** the probe runs against the synthetic receipt

### Requirement: Organization probe acceptance
The probe SHALL resolve and validate the reply exactly as the worker does. It SHALL pass only when the resolved intent sets date `2026-04-02`, correspondent ID 1 and document type ID 1, and adds exactly one tag, ID 1. Otherwise it SHALL fail with `Synthetic organization probe did not recover the expected receipt fields.` or the validation failure, and exit 1.

#### Scenario: Customized policy keeps the date
- **WHEN** a custom prompt makes the model keep the date
- **THEN** the probe fails with `Synthetic organization probe did not recover the expected receipt fields.` and exits 1

#### Scenario: Wrong probe arguments
- **WHEN** the operator runs `probe extra words`
- **THEN** the command fails with `Use probe or probe organization.` and exits 1

### Requirement: Organization probe output
On success the probe SHALL print one JSON object with `OrganizationProbe` (`passed`), `Harness`, `Model`, `Reasoning` (`low`), `PromptSha256` and a `Note` saying no Paperless document was accessed.

#### Scenario: Default prompt recovers the receipt
- **WHEN** the model proposes date `2026-04-02`, correspondent `Cedar Market`, type `Receipt` and tag `receipts`
- **THEN** the probe prints `"OrganizationProbe":"passed"` with the prompt's SHA-256 and exits 0

### Requirement: Model catalog listing
`models` SHALL print the configured harness catalog as one JSON array of model IDs and exit 0. It SHALL NOT need network access or Paperless settings. Catalog presence SHALL NOT be presented as proof of account entitlement.

#### Scenario: Claude catalog offline
- **WHEN** `PPLLM_HARNESS=claude` and the container runs `models` with `--network none`
- **THEN** stdout is a JSON array that contains `claude-sonnet-5-5`
