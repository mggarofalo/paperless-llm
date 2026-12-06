# operator-alerts Specification

## Purpose

Defines optional ntfy alerts for credential pauses: configuration, delivery and its fixed failure codes, `alerts test`, one alert per outage, recovery notices, and the rule that alerting never blocks processing or carries document data.

## Requirements

### Requirement: Optional ntfy configuration
Alerts SHALL be off when `PPLLM_NTFY_URL` is empty. When set, it SHALL be an absolute `http` or `https` URL with no user info, query or fragment, whose last path segment is a topic name of 1 to 64 letters, digits, hyphens or underscores. Alert settings SHALL be read only by `alerts`, `worker`, `once`, `check` and `retry`.

#### Scenario: Topic with a query string
- **WHEN** `PPLLM_NTFY_URL=https://ntfy.sh/topic?x=1`
- **THEN** the command fails with the topic URL rule message

### Requirement: Optional access token
`PPLLM_NTFY_TOKEN_FILE` SHALL be optional and SHALL require `PPLLM_NTFY_URL` (`PPLLM_NTFY_TOKEN_FILE requires PPLLM_NTFY_URL.`). It SHALL also require an `https` URL, so the token never crosses the network in clear text.

#### Scenario: Token over plain HTTP
- **WHEN** `PPLLM_NTFY_URL=http://ntfy.local/ppllm` and `PPLLM_NTFY_TOKEN_FILE` is set
- **THEN** the command fails with `PPLLM_NTFY_TOKEN_FILE requires an https PPLLM_NTFY_URL.` and exits 1

### Requirement: ntfy delivery
An alert SHALL be sent as one POST to the topic URL with a `text/plain` UTF-8 body and `Title`, `Priority` (`high` or `default`) and `Tags` headers, plus `Authorization: Bearer <token>` when a token file is set. The token file SHALL be 1 to 4,096 bytes with no whitespace or control characters after trimming. Redirects SHALL NOT be followed, and delivery SHALL time out after 10 seconds.

#### Scenario: Protected topic
- **WHEN** a token file is configured with an https topic
- **THEN** each alert carries `Authorization: Bearer <token>`

### Requirement: Delivery failure codes
Delivery failures SHALL be reported only as fixed codes: `alert_timeout`, `alert_transport_failed`, `alert_rejected_<status>`, `alert_token_invalid` or `alert_token_unreadable`.

#### Scenario: Topic server returns 403
- **WHEN** the ntfy server answers 403
- **THEN** delivery fails with `alert_rejected_403`

### Requirement: Test command
`alerts test` SHALL send one alert titled `Paperless LLM test alert` with body `Alert delivery works. No Paperless documents were accessed.`, default priority and tag `bell`, print `Test alert delivered.` and exit 0. It SHALL NOT contact Paperless. Without `PPLLM_NTFY_URL` it SHALL fail with `Set PPLLM_NTFY_URL to enable alerts.` A delivery failure SHALL print only its fixed code to stderr and exit 1. Any other arguments SHALL fail with `Use alerts test.`

#### Scenario: No network
- **WHEN** the container runs `alerts test` with `--network none` and `PPLLM_NTFY_URL=https://ntfy.invalid/ppllm-ci`
- **THEN** the combined output is exactly `alert_transport_failed` and the exit status is 1

### Requirement: Credential pause alerts
The worker SHALL alert only for the pause codes `auth_required` (title `Paperless LLM paused: <Account> sign-in required`), `auth_unavailable` (`Paperless LLM paused: <Account> sign-in check failed`) and `paperless_authentication_failed` (`Paperless LLM paused: Paperless token rejected`). Each alert SHALL have high priority, tag `warning`, and a message saying what to run or replace. Other pauses, such as `rate_limited`, SHALL NOT alert.

#### Scenario: Rate limit
- **WHEN** the worker pauses with `rate_limited`
- **THEN** no alert is sent

#### Scenario: Token rejected
- **WHEN** Paperless answers 401 and alerts are configured
- **THEN** one alert titled `Paperless LLM paused: Paperless token rejected` is sent

### Requirement: One alert per outage
After a successful delivery the worker SHALL record the outstanding code and time in `alerts.json` in the state directory. It SHALL NOT alert again while the same code is outstanding, including across restarts. A different credential code SHALL send a new alert and replace the record.

#### Scenario: Restart loop without sign-in
- **WHEN** the worker restarts 10 times while the harness sign-in is missing
- **THEN** exactly one `auth_required` alert is sent

### Requirement: Recovery notice
When an alert is outstanding and its cause is resolved, the worker SHALL send one notice titled `Paperless LLM resumed` with body `Processing resumed after <reason>.`, default priority and tag `white_check_mark`, then delete `alerts.json`. If the notice cannot be delivered, the record SHALL stay and the notice SHALL be retried later.

#### Scenario: Token replaced
- **WHEN** a Paperless token alert is outstanding and the operator replaces the token and restarts the worker
- **THEN** startup reads the taxonomy and the recovery notice is sent

### Requirement: What counts as recovery
An outstanding `paperless_authentication_failed` SHALL resolve after any cycle that reads Paperless without a pause, or after a successful startup taxonomy read. An outstanding `auth_required` or `auth_unavailable` SHALL resolve only after a cycle in which an inference completed; a startup sign-in check alone SHALL NOT resolve it.

#### Scenario: Re-login with nothing to process
- **WHEN** a sign-in alert is outstanding, the operator signs in again, and no job runs inference in the next cycle
- **THEN** the alert stays outstanding and no recovery notice is sent yet

### Requirement: Alerting never blocks processing
A delivery failure SHALL be logged as `Operator alert not delivered: <code>` (or `alert_failed` for an unexpected error) and retried at the next observation; it SHALL NOT record the alert as sent, stop the worker or change job state. A state file that cannot be read SHALL be treated as no outstanding alert, and one that cannot be written SHALL be logged and skipped. Alerts SHALL NOT contain document content, metadata, the topic URL or credentials.

#### Scenario: ntfy down during an outage
- **WHEN** an `auth_required` pause occurs and ntfy is unreachable
- **THEN** the worker logs `Operator alert not delivered: alert_transport_failed`, keeps processing on schedule, and tries the alert again at the next poll
