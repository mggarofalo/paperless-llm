## Why

When a document carries a tag, correspondent or document type that the worker's Paperless token cannot see (for example a private object owned by another user), building the model payload throws while mapping the current IDs to names. The attempt is recorded as `inference_failed`, retried twice, and the job ends `Failed` with no hint of the cause. Documents with another user's private tag can never be organized.

## What Changes

- A current tag that is not in the visible taxonomy is left out of `document.tags` in the model payload, and the job carries on. Sync only ever adds tags and keeps every current tag ID in its PATCH, so the hidden tag is preserved.
- A current correspondent or document type that is not in the visible taxonomy fails the job at once, without retries, with the new fixed code `current_taxonomy_not_visible`. The model would otherwise see the field as empty and could replace a value the owner restricted. The operator fixes the token's permissions and runs `retry`.

Out of scope:

- Changing the prompt instructions, the output contract or the validator.
- Letting the model see, keep or replace a hidden correspondent or document type.
- Any change to how sync writes tags.

Compatibility: `current_taxonomy_not_visible` is a new value of the persisted job `ErrorCode`; older versions read it as an opaque string, so rollback is a plain revert. No job, checkpoint, journal or run file layout changes. The data sent to the model changes only by omitting names the token cannot see. The set of Paperless fields the worker can write does not change.

## Capabilities

### Modified Capabilities

- `organization-prompt`: current tags the token cannot see are omitted instead of failing the request; a hidden correspondent or document type fails with `current_taxonomy_not_visible`.
- `job-processing`: new fixed failure code `current_taxonomy_not_visible`, which fails the job on its first attempt.

## Impact

- `src/PaperlessLlm/Intent/NamedIntentContract.cs` (payload naming).
- `src/PaperlessLlm/Organizer/OrganizerWorker.cs` (failure code and retry).
- Offline evaluation uses the same payload builder; its synthetic cases have visible taxonomy, so its results do not change.
