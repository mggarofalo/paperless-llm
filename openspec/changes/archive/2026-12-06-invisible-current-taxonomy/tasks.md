## 1. Payload naming

- [x] 1.1 Omit current tags missing from the visible taxonomy in `NamedIntentContract.Payload`; throw a dedicated `current_taxonomy_not_visible` exception for a hidden correspondent or document type. Cover both with synthetic tests.

## 2. Job failure handling

- [x] 2.1 Map the exception to `current_taxonomy_not_visible` in `OrganizerWorker` and fail the job on its first attempt. Cover with an organizer test that also checks a hidden tag no longer fails the job.
- [x] 2.2 Re-read the taxonomy when the fresh document refers to an ID missing from the cycle's snapshot, so a newly created object is not mistaken for a hidden one. Cover with an organizer test.

## 3. Operator docs

- [x] 3.1 Explain `current_taxonomy_not_visible` and the hidden-tag behaviour next to `retry` in docs/operations.md.

## 4. Wrap up

- [x] 4.1 Run `openspec validate --strict`, the test suite and pre-commit.
- [ ] 4.2 Manual deployment acceptance (owner, after release; tracked on the issue): on a document carrying a tag the service account cannot view, confirm the job completes and the hidden tag is still on the document after sync.
- [x] 4.3 Archive the change as the last commit on the branch.
