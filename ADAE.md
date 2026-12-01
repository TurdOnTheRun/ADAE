# Acceptance Driven Agentic Engineering (ADAE)

## Specification

- Use `spec/` with recursive `capabilities/`. Each node has `description.md` (purpose and status), `rules/`, `tests/`, and optional `fixtures/`.
- One Markdown file per rule or acceptance test, with a stable frontmatter `id`. Acceptance IDs are unique; repeating an ancestor's rule ID overrides it. Other rules accumulate.
- Group rules under `engineering/`, `interface/`, and `domain/` as needed. Interface includes accessibility conventions; tests verify concrete behavior.
- Tests define behavior, scope, and interactions; untested behavior is not promised. Prohibitions require tests. Ancestor acceptance requirements still apply.
- Link fixtures directly with relative Markdown links. Share assets at the nearest common ancestor; no symlinks or per-test folders.
- Capability status describes only its own lifecycle: `draft` (new, incompletely planned), `planned` (ready for first implementation), `implemented` (previously implemented and active). Added criteria do not reset `implemented`; results determine current acceptance. Status does not propagate upward.

## Dev flow

1. **Planning:** define or revise the specification. Finish changes to existing capabilities within the session; new capabilities may remain `draft`. Commit and push after every planning session.
2. **Implementation:** sync safely with the remote; identify the agreed planning commit and comparison baseline, then inspect the changes. Implement only the requested `planned` or `implemented` capabilities. The full agreed specification governs: preserve rules, criteria, evaluators, gates, and reference fixtures; only lifecycle status may advance to `implemented`. Review changed criteria against executable assertions even when existing IDs pass. Requirement changes return to planning.
3. **Evaluation:** the evaluation agent runs acceptance tests for implemented capabilities within the agreed scope, including newly implemented capabilities and relevant ancestor/regression tests. It collects automated verdicts, judges agent tests, and requests explicit human verdicts with evidence. It changes neither specifications nor capability status.
4. **Completion:** fix blocking failures within scope and reevaluate. Finalize only when required acceptance tests and the development gate pass; otherwise report blockers, pending human verdicts, or work requiring expanded scope/replanning.

These activities belong to **dev**. Production monitoring is outside scope.

## Execution setup

- The agent discovers or creates, verifies, and maintains setup instructions, suite/report integration, and development checks in the project's `AGENTS.md` under `## ADAE`. Reference existing documentation rather than duplicate it.
- Execution setup may change during implementation; it must not weaken agreed acceptance or omit required checks. Record working directories with commands and stage/environment differences only where needed.

## Evaluation and gates

- Test frontmatter declares `evaluator`: `automated` (runner decides), `agent` (evaluation agent judges), or `human` (person judges). Who launches the test is irrelevant. Human tests remain `pending-human` until a verdict is supplied.
- `required_from` defaults to `dev`: required before dev completion. `test` adds requirements for the test stage; `prod` adds requirements before production release. Gates are cumulative. Later requirements may run early but do not block earlier gates; deferral is not a pass.
- Gates determine when a pass is required, not where tests run. The project defines suitable environments; `prod` does not require execution against live production.
- Automated implementations reference acceptance IDs via runner metadata, individually or in groups; Markdown does not reference code paths. Multiple executable tests may share one acceptance ID.
- One project command runs the automated suite with machine-readable results. Aggregate one outcome per ID: pass requires at least one mapped test and every mapped test executing and passing. Failures fail acceptance; blocked, skipped, expected-failure, or incomplete execution cannot pass. Missing mappings are `not-run`; unknown IDs are reporting errors.
- Reconcile every selected automated ID. A required criterion without a valid pass means **not accepted**, even if the suite command succeeds. ID mapping establishes traceability, not completeness of assertions.
- Agents own code-level unit tests, which need no acceptance ID and remain part of the development gate.

## Results

- Store runs in `.adae/runs/<run-id>/results.json`, evidence in `evidence/`, outside Git. Keep a flat list with each test's owning capability; derive own/subtree summaries for display.
- Record selected capability roots (including their subtrees), gate, environment, specification/code commits, and outcomes for every selected test: `passed`, `failed`, `blocked`, `pending-human`, or `not-run`. Include applicable ancestor/regression tests with their actual owners. Evidence paths are relative to the run folder; retain individual executable results.
- Recorded acceptance runs use committed inputs; ordinary development tests may use uncommitted edits. Historical passes do not verify changed code, specifications, or environments.

Templates: `description.md`, `rule.md`, `test.md`, `results.json`, and `templates/AGENTS.md`.
