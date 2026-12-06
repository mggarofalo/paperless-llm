# offline-evaluation Specification

## Purpose

Defines the developer-only `PaperlessLlm.Eval` tool: the case file, mandatory train or holdout split, `export`, `score`, `compare`, and `experiment` runs through the Codex CLI or the production Claude bridge. It is not part of the deployed worker.

## Requirements

### Requirement: Evaluation commands
`PaperlessLlm.Eval` SHALL provide `export`, `score`, `compare` and `experiment`. With no arguments it SHALL print usage and exit 2; with `help`, `--help` or `-h` it SHALL print usage and exit 0. An unknown command, a missing or repeated option, an option without a value, or invalid input SHALL print a message and exit 2.

#### Scenario: Unknown command
- **WHEN** the developer runs `PaperlessLlm.Eval publish`
- **THEN** stderr shows `Unknown command 'publish'.` and the exit status is 2

### Requirement: Offline commands stay offline
`export`, `score` and `compare` SHALL NOT use the network, a Paperless client or any sign-in.

#### Scenario: Scoring on an offline machine
- **WHEN** the developer runs `score` with no network
- **THEN** the report is written from local files

### Requirement: Experiment cancellation
Pressing Ctrl+C during `experiment` SHALL stop active stage process trees, save partial stage artifacts and exit 130.

#### Scenario: Interrupted experiment
- **WHEN** the developer presses Ctrl+C while 4 stages are running
- **THEN** all 4 process trees stop, their bounded logs are saved and the exit status is 130

### Requirement: Case file format
A case file SHALL be UTF-8 JSON Lines with camel-case properties, one case per line; blank lines SHALL be ignored. Each case SHALL have a unique non-empty `caseId`, `split` `train` or `holdout`, `pageCount` 0 to 10, a `document`, a `taxonomy` and an `expected` reference. Any violation SHALL fail with a message naming the case or line number.

#### Scenario: Duplicate case ID
- **WHEN** two lines both have `caseId` `sample-01`
- **THEN** reading fails with `Case IDs must be nonempty and unique (line 2).`

### Requirement: Case reference rules
Expected title actions SHALL be `keep`, `set`, `preserve` or `ignore`; date, correspondent and type actions `keep`, `set` or `ignore`. A `set` reference SHALL have a value. Correspondent and type references, expected tag IDs and protected tag IDs SHALL exist in the case taxonomy, and protected tag IDs SHALL already be on the document. `mustReplace` OCR SHALL require at least one page.

#### Scenario: Protected tag not on the document
- **WHEN** a case lists protected tag 2 but its document has no tag 2
- **THEN** reading fails with `Case '<id>' protected tag IDs must be present in the input document.`

### Requirement: Split selection is mandatory
`export`, `score` and `experiment` SHALL require `--split train` or `--split holdout` and SHALL use only cases from that split, so a train run never sends or scores holdout cases. A split with no cases SHALL fail.

#### Scenario: Holdout kept out of a train run
- **WHEN** the developer runs `experiment --split train` on a file with train and holdout cases
- **THEN** only train cases reach the model

### Requirement: Export tasks
`export CASES DIR --split S` SHALL write `DIR/tasks.jsonl` with one record per selected case: `case_id`, `split`, `page_images` (paths only, never opened or copied), `system_prompt`, `schema` (the ID-based intent schema) and `input` (the payload built by the production prompt builder). `system_prompt` SHALL be the built-in metadata instructions, or the text of `--instructions-file` when given. Expected references and curator `notes` SHALL never be exported.

#### Scenario: Custom instructions
- **WHEN** the developer exports with `--instructions-file eval/prompts/preserve-context-v1.txt`
- **THEN** each task's `system_prompt` is that file's text and `input` and `schema` are unchanged

### Requirement: Candidate output import
`score CASES OUTPUTS --split S --version NAME --out FILE` SHALL read candidate intents from a JSON Lines file of `{"case_id", "intent"}` or `{"case_id", "intent_json"}` records, or from a directory of `<caseId>.json` files, ignoring `provenance.json` and files that match no case. Malformed records and duplicate case outputs SHALL count as invalid.

#### Scenario: Directory import
- **WHEN** OUTPUTS is an experiment directory with `sample-01.json`, `provenance.json` and `notes.json`
- **THEN** only `sample-01.json` is imported

### Requirement: Score candidate outputs
The scorer SHALL apply the production validator to each candidate, then check resulting metadata, protected tags, tag additions, OCR replacement and OCR key and forbidden facts. The report SHALL hold per-case checks, totals, missing outputs, schema and validator failure counts, OCR fact counts and critical failures, with `--model` and `--harness` recorded as provenance.

#### Scenario: Missing output
- **WHEN** a selected case has no candidate output
- **THEN** the report counts it under missing outputs and marks the case invalid

#### Scenario: Validator rejection
- **WHEN** a candidate adds a protected tag
- **THEN** the case counts as a validator failure and contributes zero matched OCR facts

### Requirement: Supplementary score reports
With `--references FILE`, `score` SHALL also write `<out>.regions.json` with region, signed-amount, identifier and anchor metrics. With `--regressions FILE`, it SHALL write `<out>.regressions.json` for the reviewed partial checks. Both SHALL sit beside the main report and SHALL NOT change its schema.

#### Scenario: Regression gate
- **WHEN** the developer passes `--regressions manual-regression-references.json --out score.json`
- **THEN** `score.regressions.json` is written next to `score.json`

### Requirement: Compare two reports
`compare --baseline A --candidate B --out FILE` SHALL fail when the reports' splits or case sets differ. Otherwise it SHALL write per-check baseline and candidate scores with the change in passes, plus critical failure, schema failure and OCR key-fact totals and deltas.

#### Scenario: Different splits
- **WHEN** the baseline is a train report and the candidate a holdout report
- **THEN** the command fails with `Baseline and candidate splits differ.` and exits 2

### Requirement: Experiment runs
`experiment --cases FILE --split S --recipe RECIPE --out DIR` SHALL run each selected case through a fresh model process and write `<caseId>.json` for each valid final answer, `<caseId>.error.txt` for each failed case, per-stage logs and provenance, and a run `provenance.json`. A case whose `pageCount` differs from its number of page images SHALL fail.

#### Scenario: Stage timeout
- **WHEN** a stage runs longer than `--timeout`
- **THEN** its process tree is stopped, the case gets an `.error.txt` record and no `.json` output

### Requirement: Experiment limits
`--out` SHALL be new or empty. `--concurrency` SHALL be 1 to 32 (default 1) and `--timeout` 10 to 1,800 seconds per stage (default 300). Case IDs SHALL be usable as file names on every platform.

#### Scenario: Reused output directory
- **WHEN** `--out` already contains files
- **THEN** the command fails with `Output directory '<dir>' must be empty; choose a fresh run directory.`

#### Scenario: Reserved file name
- **WHEN** a case ID is `CON`
- **THEN** the experiment fails because the ID cannot be an output file name

### Requirement: Recipes
A recipe SHALL require `id` and `promptFile`, and SHALL accept `pipeline` (`single`, `ocr-first`, `pagewise`, `pagewise-compose`, `refine`, `ledger`, `dual`), `reasoning` (`low`, `medium`, `high`), `outputContract`, `ocrContext`, `auxiliaryContext`, `draftContext`, `taxonomy`, `contextOrder`, `imageMode`, `imageVariants` and `includeFinalImages`. Any value outside the documented set SHALL fail.

#### Scenario: Unknown pipeline
- **WHEN** a recipe sets `pipeline: parallel`
- **THEN** the experiment fails with `Invalid recipe pipeline.`

### Requirement: Named output in experiments
`outputContract` SHALL default to `ids`. `names` SHALL require `pipeline: single` and `taxonomy: full`, and SHALL resolve names with the production named contract before writing the case output.

#### Scenario: Named output with shortlist
- **WHEN** a recipe sets `outputContract: names` and `taxonomy: shortlist`
- **THEN** the experiment fails with `Named output requires the full taxonomy.`

### Requirement: Codex experiment harness
With `--harness codex` (the default, model `gpt-6-luna` unless `--model` is given), each stage SHALL run `codex exec --json --ephemeral --ignore-user-config --skip-git-repo-check --disable shell_tool --disable multi_agent --sandbox read-only` with web search disabled, in a temporary working directory, reading the prompt from stdin. A stage that emits any tool event or no final message SHALL be rejected.

#### Scenario: Tool event
- **WHEN** the Codex event stream contains a tool call
- **THEN** the stage fails with `Codex emitted a tool event; result rejected.`

### Requirement: Claude experiment harness
With `--harness claude`, the experiment SHALL run each case through the production `runner/claude-bridge.mjs infer` with the worker's environment allowlist, so it uses the same pinned binary, flags and structured-output checks. It SHALL require `--runner-home`, the directory holding the Claude Code sign-in, and a `single` pipeline.

#### Scenario: Missing runner home
- **WHEN** the developer runs `experiment --harness claude` without `--runner-home`
- **THEN** the command fails with `The claude harness requires --runner-home, the directory holding the Claude Code sign-in.`

#### Scenario: Multi-stage recipe
- **WHEN** a recipe with `pipeline: refine` runs under `--harness claude`
- **THEN** the command fails because the claude harness supports only single-stage recipes

### Requirement: Claude experiment settings and records
The Claude experiment SHALL use the recipe's reasoning as the effort, default `--model` to `claude-sonnet-5-5`, and accept `--bridge` to override the bridge path. Only PNG and JPEG page images SHALL be sent. A bridge error code SHALL become the case's `.error.txt` record, and stage provenance SHALL record the harness, the bridge fingerprint and forwarded token counts.

#### Scenario: Bridge reports a rate limit
- **WHEN** the bridge emits `rate_limited` for a case
- **THEN** that case gets an `.error.txt` naming the code and no `.json` output
