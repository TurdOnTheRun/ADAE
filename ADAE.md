# Acceptance Driven Agentic Engineering (ADAE)

## Specification

- Use `spec/` with recursive `capabilities/`. Each node has `description.md` (purpose), `rules/`, `tests/`, and optional `fixtures/`.
- One Markdown file per rule or acceptance test, with a stable frontmatter `id`. Acceptance IDs are unique; repeating an ancestor's rule ID overrides it. Other rules accumulate.
- Group rules under `engineering/`, `interface/`, and `domain/` as needed. Interface includes accessibility conventions; tests verify concrete behavior.
- Tests define behavior, scope, and interactions; untested behavior is not promised. Prohibitions require tests. Ancestor acceptance requirements still apply.
- Link fixtures directly with relative Markdown links. Share assets at the nearest common ancestor; no symlinks or per-test folders.
- Specifications describe the product, not work status. No capability statuses or separate task/handoff file are needed.

## Dev flow

1. **Planning:** start a change branch from `main`. Its first commit changes only `spec/` and is named `spec: <change description>`. The subject defines the branch name: `spec: Add keyboard controls` → `change/add-keyboard-controls`. Commit and push this agreement before implementation.
2. **Implementation:** use the first spec commit's diff against its parent to identify added, modified, and removed requirements. Implement those changes in as many subsequent commits as necessary; do not modify `spec/`. Requirement changes require a new planning agreement, never an implementation-side edit.
3. **Evaluation:** the evaluation agent verifies the complete resulting specification, including inherited rules, and reviews changed criteria against executable assertions—even when existing IDs pass. The planning diff identifies work; it does not limit obligations. Collect automated verdicts, judge agent tests, and request explicit human verdicts with evidence.
4. **Completion:** all project-wide `dev` acceptance tests and development checks must pass before merge. Fix failures and reevaluate; report blockers without weakening the agreement. Integrate current `main` and verify the resulting code before merging. Changes from `main` are integration updates, not permission to revise the branch's agreement.

Branch commits/pushes may preserve unfinished or blocked work; merging requires acceptance. These activities belong to **dev**. Before release, the **test** gate reruns every acceptance test in the test environment. Production monitoring is outside scope.

## Execution setup

- The agent discovers or creates, verifies, and maintains setup instructions, suite/report integration, and development checks in the project's `AGENTS.md` under `## ADAE`. Reference existing documentation rather than duplicate it.
- Execution setup may change during implementation; it must not weaken agreed acceptance or omit required checks. Record working directories with commands and stage/environment differences only where needed.

## Evaluation and gates

- Test frontmatter declares `evaluator`: `automated` (runner decides), `agent` (evaluation agent judges), or `human` (person judges). Who launches the test is irrelevant. Human tests remain `pending-human` until a verdict is supplied.
- `required_from` is `dev` (default: must pass before merge) or `test` (may wait until release verification). Dev evaluates every `dev` criterion across the project; test evaluates every `dev` and `test` criterion again. No capability-scoped gate. Deferral is not a pass; implementation cannot change gates to bypass failures.
- Automated implementations reference acceptance IDs via runner metadata, individually or in groups; Markdown does not reference code paths. Multiple executable tests may share one acceptance ID.
- One project command runs the automated suite with machine-readable results. Aggregate one outcome per ID: pass requires at least one mapped test and every mapped test executing and passing. Failures fail acceptance; blocked, skipped, expected-failure, or incomplete execution cannot pass. Missing mappings are `not-run`; unknown IDs are reporting errors.
- Reconcile every automated ID required by the current gate. A required criterion without a valid pass means **not accepted**, even if the suite command succeeds. ID mapping establishes traceability, not completeness of assertions.
- Agents own code-level unit tests, which need no acceptance ID and remain part of the development gate.

## Results

- Store runs in `.adae/runs/<run-id>/results.json`, evidence in `evidence/`, outside Git. Keep a flat list with each test's owning capability; derive own/subtree summaries for display.
- Record gate, environment, planning/specification/code commits, and outcomes for every test required by the gate: `passed`, `failed`, `blocked`, `pending-human`, or `not-run`. Evidence paths are relative to the run folder; retain individual executable results.
- Recorded acceptance runs use committed inputs; ordinary development tests may use uncommitted edits. Historical passes do not verify changed code, specifications, or environments.

Templates: `description.md`, `rule.md`, `test.md`, `results.json`, and `templates/AGENTS.md`.
