# Acceptance Driven Agentic Engineering (ADAE)

## Specification

- Use `spec/` with recursive `capabilities/`. Each node has `description.md` (purpose), `rules/`, `acceptance/`, and optional `fixtures/`.
- One Markdown file per rule or acceptance criterion, with a stable frontmatter `id`. Criterion IDs are unique; repeating an ancestor's rule ID overrides it. Other rules accumulate.
- Criteria define what must hold and include verification instructions. Tests check criteria; evaluation collects evidence and determines whether criteria are satisfied.
- Group rules under `engineering/`, `interface/`, and `domain/` as needed; tests verify concrete behavior.
- Criteria define behavior, scope, and interactions; unspecified behavior is not promised. Prohibitions require criteria and verification. Ancestor acceptance requirements still apply.
- Link fixtures directly with relative Markdown links. Share assets at the nearest common ancestor; no symlinks or per-criterion folders.

## Dev flow

1. **Planning:** start a change branch from `main` with one or more `spec: <change description>` commits, each changing only `spec/`. Commit and push the agreed plan before implementation.
2. **Implementation:** prefer writing automated acceptance tests before feature code, referencing the specified IDs; then implement, test, and refactor. An initial failure is useful, not mandatory. Agent/human tests may use Markdown procedures without code equivalents. Implementation never edits `spec/`; requirement changes return to planning for a new `spec:` commit on the same branch, without rewriting history.
3. **Evaluation:** commit the completed implementation and invoke the evaluation agent for a separate pre-merge evaluation using the checklist below and the `dev` gate.
4. **Completion:** merge only after required criteria are satisfied and development checks pass for the code that actually gets merged. On failures, fix, commit, and evaluate again; report blockers without weakening the agreement.

Branch commits/pushes may preserve unfinished or blocked work. These activities belong to **dev**. Production monitoring is outside scope.

## Execution setup

- The agent discovers or creates, verifies, and maintains setup instructions, suite/report integration, and development checks in the project's `AGENTS.md` under `## ADAE`. Reference existing documentation rather than duplicate it.
- Execution setup may change during implementation; it must not weaken agreed acceptance or omit required checks. Record working directories with commands and stage/environment differences only where needed.

## Evaluation and gates

- Criterion frontmatter declares `evaluator`: `automated` (runner decides), `agent` (evaluation agent judges), or `human` (person judges). Human-evaluated criteria remain `pending-human` until a verdict is supplied.
- `required_from` is `dev` (default: must pass before merge) or `test` (required before release). Dev evaluates every `dev` criterion across the project; test reruns every `dev` and `test` criterion in the test environment. Later-gate failures remain visible but do not block dev. Deferral is not a pass; implementation cannot change gates to bypass failures.
- Automated tests reference criterion IDs via runner metadata, individually or in groups; Markdown does not reference code paths. Multiple executable tests may verify one criterion.
- The automated suite command supports gate selection and machine-readable results. Aggregate one outcome per ID: pass requires at least one mapped test and every mapped test executing and passing. Blocked, skipped, expected-failure, or incomplete execution cannot pass. Missing mappings are `not-run`; unknown IDs are reporting errors.
- Reconcile every automated criterion ID required by the current gate. A required criterion without a valid pass means **not accepted**, even if the suite command succeeds.
- Agents own code-level unit tests, which need no criterion ID and remain part of the development gate.

## Evaluation agent checklist

1. **Verify inputs:** record the commit being evaluated as `revision` and the gate. Run evaluation on that commit without uncommitted code or specification changes. Generated results and evidence are allowed.
2. **Review the diff:** review new or changed criteria and test implementations from this branch, including relevant conflict resolutions. Check that mapped assertions cover their criteria, applying inherited rules—even when existing IDs pass.
3. **Run the gate:** evaluate all acceptance criteria required by the gate.
4. **Run development checks:** run the project's development checks.
5. **Report:** write results and evidence, record inadequate assertion coverage in `coverage_findings`, and report development-check failures. Any coverage finding blocks acceptance even when automated verdicts pass; keep those verdicts unchanged. Do not edit the specification or implementation during evaluation.
6. **Confirm validity:** ensure evaluated code and specification remain unchanged. Any subsequent code/specification change requires a new evaluation before merge.

## Results

- Store formal evaluation reports in `.adae/runs/<run-id>/results.json` and evidence in `.adae/runs/<run-id>/evidence/`, outside Git. Keep one result per criterion with its owning capability.
- Record `revision` (evaluated code and specification), gate, environment, and outcomes for every required criterion: `passed`, `failed`, `blocked`, `pending-human`, or `not-run`. Evidence paths are relative to the run folder; retain individual executable test results.
- `coverage_findings` lists blocking review findings with `criterion_id` and `summary`; use an empty list when none remain.
- Ordinary development runs may use uncommitted changes and need no ADAE report. Historical passes do not verify changed code, specifications, or environments.

Templates: `description.md`, `rule.md`, `criterion.md`, `results.json`, and `templates/AGENTS.md`.
