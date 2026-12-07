## 1. Payload naming

- [ ] 1.1 Omit current tags missing from the visible taxonomy in `NamedIntentContract.Payload`; throw a dedicated `current_taxonomy_not_visible` exception for a hidden correspondent or document type. Cover both with synthetic tests.

## 2. Job failure handling

- [ ] 2.1 Map the exception to `current_taxonomy_not_visible` in `OrganizerWorker` and fail the job on its first attempt. Cover with an organizer test that also checks a hidden tag no longer fails the job.

## 3. Wrap up

- [ ] 3.1 Run `openspec validate --strict`, the test suite and pre-commit.
- [ ] 3.2 Manual deployment acceptance (owner): on a document carrying a tag the service account cannot view, confirm the job completes and the hidden tag is still on the document after sync.
- [ ] 3.3 Archive the change as the last commit on the branch.
