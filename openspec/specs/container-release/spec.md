# container-release Specification

## Purpose

Defines what ships and how: the Docker image and Compose contract, the CI checks every change must pass, and the tag-triggered release workflow with immutable versions and `latest`/`stable` channels that never move backward.

## Requirements

### Requirement: Runtime image
The release image SHALL run `dotnet PaperlessLlm.dll` as its entrypoint with `worker` as the default command, as the non-root `app` user (UID 1654), with a read-only root file system and a writable `/tmp`. It SHALL set `DOTNET_EnableDiagnostics=0` and carry OCI labels for source, version and revision.

#### Scenario: Non-root, read-only
- **WHEN** CI runs the image with `--read-only --tmpfs /tmp`
- **THEN** `--help` succeeds and `id -u` is not 0

### Requirement: Bundled runtime dependencies
The image SHALL bundle Node 24, the runner bridges with dependencies installed by `npm ci --ignore-scripts --omit=dev` followed by the offline brace-expansion repair, the native Claude Code binary for its architecture, Poppler utilities and CA certificates.

#### Scenario: Bundled tools run
- **WHEN** CI runs `pdftoppm -v` and the claude `auth status` in the image
- **THEN** both run on that architecture

### Requirement: Data volumes in the image
The image SHALL create `/data/auth`, `/data/state` and `/data/audit` owned by `app` with mode 0700, and SHALL set `PPLLM_AUTH_DIRECTORY`, `PPLLM_STATE_DIRECTORY` and `PPLLM_AUDIT_DIRECTORY` to them.

#### Scenario: Fresh volume
- **WHEN** an empty named volume is mounted at `/data/state`
- **THEN** the `app` user can write job files there

### Requirement: Compose hardening
The released `compose.yaml` SHALL use project name `paperless-llm` and image `${PPLLM_IMAGE:-ghcr.io/mggarofalo/paperless-llm:v<version>}`. Every service SHALL run read-only with all capabilities dropped, `no-new-privileges`, a 512 MiB `/tmp` tmpfs and JSON-file logs rotated at 3 files of 10 MiB. No service SHALL publish a port.

#### Scenario: Mutable channel
- **WHEN** `.env` sets `PPLLM_IMAGE=ghcr.io/mggarofalo/paperless-llm:stable`
- **THEN** Compose uses that image instead of the pinned version

### Requirement: Compose worker service
The `worker` service SHALL restart unless stopped, pass the documented `PPLLM_*` settings, mount the `paperless_token` secret from `./secrets/paperless_token.txt` at `/run/secrets/paperless_token`, use the `auth`, `organizer-state` and `audit` volumes, allow 30 seconds to stop, and run `health` as its health check. `PPLLM_PAPERLESS_URL` SHALL be required.

#### Scenario: Missing URL
- **WHEN** `.env` does not set `PPLLM_PAPERLESS_URL`
- **THEN** Compose refuses to start the worker with `Set the Paperless URL in .env`

### Requirement: Compose sign-in service
The `auth` service SHALL exist only in the `setup` profile, run `auth login`, receive only `PPLLM_HARNESS` and `PPLLM_MODEL`, and mount only the `auth` volume, so sign-in never sees the Paperless token.

#### Scenario: Sign-in container
- **WHEN** the operator runs `docker compose --profile setup run --rm auth`
- **THEN** the container runs `auth login` with the auth volume and no Paperless secret

### Requirement: CI test job
Every pull request and push to `main` SHALL run, on Ubuntu with .NET 10: a locked restore, the Node tests for the runner and scripts, the complexity limit, the .NET tests with coverage, and the coverage floors.

#### Scenario: Complexity regression
- **WHEN** a pull request adds a production function with cyclomatic complexity 11
- **THEN** the test job fails

### Requirement: CI container checks
On native amd64 and arm64 runners, CI SHALL build the image, run smoke checks and run the synthetic end-to-end acceptance script. The smoke checks SHALL confirm the version, `--help`, `auth status` and offline `models` for both harnesses, `status` on a fresh volume, `alerts test` printing only `alert_transport_failed`, a non-root user with Poppler, and `docker compose --env-file .env.example config`.

#### Scenario: Claude binary on arm64
- **WHEN** the arm64 smoke job runs `auth status` with `PPLLM_HARNESS=claude` and `--network none`
- **THEN** the bundled binary runs and the output is exactly `{"Harness":"claude","SignedIn":false}`

### Requirement: Release tag validation
Pushing a tag matching `vMAJOR.MINOR.PATCH` (no leading zeros) SHALL start the release workflow. It SHALL fail unless the tag equals `v` plus the project `Version` and the tagged commit is an ancestor of `origin/main`. It SHALL then run the full CI workflow before publishing. Release runs SHALL be serialized and never cancelled for a newer one.

#### Scenario: Version mismatch
- **WHEN** the tag is `v0.5.2` and the project version is `0.5.1`
- **THEN** the workflow fails with `Version mismatch` and publishes nothing

### Requirement: Published versions are immutable
The workflow SHALL refuse to publish when a GitHub release with the tag already exists, or when the image tag already exists. It SHALL treat the image tag as absent only when the registry answers with the exact not-found error; any other inspection error SHALL stop publication.

#### Scenario: Registry error
- **WHEN** inspecting the image tag fails with an authentication error
- **THEN** the workflow stops with `Could not establish image-tag absence; refusing publication.`

### Requirement: Image and asset publication
The workflow SHALL build and push one image index for `linux/amd64` and `linux/arm64` with provenance and an SBOM, tagged with the version. It SHALL pull the image by digest and require `--version` to print the version. It SHALL create the GitHub release, not marked latest, with `compose.yaml`, `env.example`, `organization.txt`, `image-digest.txt` and `SHA256SUMS`, then download the assets and verify the checksums.

#### Scenario: Release assets
- **WHEN** `v0.5.1` publishes
- **THEN** the release has the 5 assets and `image-digest.txt` holds `ghcr.io/mggarofalo/paperless-llm@sha256:…`

### Requirement: Channel promotion never moves backward
After publication, the workflow SHALL point `latest` and `stable` at the new digest only when the version is greater than or equal to every published, non-draft, non-prerelease stable version, compared numerically by major, minor and patch. Otherwise it SHALL leave both channels unchanged and succeed.

#### Scenario: Delayed older build
- **WHEN** `v0.4.2` finishes publishing after `v0.5.1` is already published
- **THEN** `latest` and `stable` keep pointing at `v0.5.1`

#### Scenario: Numeric comparison
- **WHEN** `v0.10.0` publishes and `v0.9.3` is the highest published version
- **THEN** the channels move to `v0.10.0`

### Requirement: Promotion is verified
After moving the channels, the workflow SHALL check that both `latest` and `stable` resolve to the new digest, and only then mark the GitHub release as latest.

#### Scenario: Channel mismatch
- **WHEN** `stable` does not resolve to the new digest after promotion
- **THEN** the workflow fails and the release is not marked latest

### Requirement: Promotion policy input
The promotion policy SHALL ignore published tags that are not stable `vMAJOR.MINOR.PATCH` versions, and SHALL reject a candidate that is not one.

#### Scenario: Prerelease-style tag ignored
- **WHEN** the published tags include `v0.6.0-rc.1` and `v0.5.1`, and the candidate is `v0.5.2`
- **THEN** the policy returns true

#### Scenario: Bad candidate
- **WHEN** the candidate is `0.5.2` without the `v`
- **THEN** the policy throws `Candidate must be a stable vMAJOR.MINOR.PATCH tag`
