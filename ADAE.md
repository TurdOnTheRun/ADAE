# Acceptance Driven Agentic Engineering (ADAE)

- Store the specification in `spec/`, with recursively nested `capabilities/`; no fixed epic or feature levels.
- Each node has `description.md` (purpose), `rules/` (constraints), `tests/` (acceptance), and optional `fixtures/`.
- Store each rule and acceptance test in its own Markdown file with a stable `id` in YAML frontmatter. Test IDs are unique; rule IDs repeat only to override an ancestor rule.
- Organize rules under `engineering/`, `interface/`, and `domain/` as needed. Interface includes shared accessibility conventions; acceptance tests verify concrete accessible behavior.
- Tests define behavior, scope, and interactions. Untested behavior is not promised; prohibitions require tests.
- Tests at any level can exercise its descendants together. Ancestor acceptance requirements still apply.
- Rules cascade. The nearest definition of the same rule ID wins; other rules accumulate.
- Tests link directly to separate fixtures using relative Markdown links; no per-test folders or symlinks. Store shared fixtures once at the nearest common ancestor. Keep generated evidence separate.
- Planning may change acceptance tests. Implementation must preserve them, including expected results and reference fixtures; changes require returning to planning.
- Planning and implementation are session modes, not capability statuses. Finish planning changes to existing capabilities within the session; commit and push after every planning session to preserve and share its history.
- Track each capability's own status in `description.md` frontmatter: `draft` (new, incompletely planned), `planned` (ready for first implementation), `changes-planned` (previously implemented, with agreed changes), or `implemented` (implementation complete, verification separate). Existing capabilities never return to `draft`.
- Implementation targets selected `planned` or `changes-planned` capabilities, then marks them `implemented` and evaluates their acceptance tests. Status does not propagate to ancestors.
- Store run results locally in `.adae/runs/<run-id>/results.json`, with evidence alongside in `evidence/`; keep runs out of Git. Record specification and code commits, using committed inputs. Keep results as a flat list with each test's owning capability; derive own/subtree summaries by capability when displayed. Previous passes do not verify changed code or specifications.
- Agents own implementation-level unit tests in the codebase. Acceptance tests may require automated, agent, or human evaluation.
- Focus on developing correct features; production monitoring is outside scope.

Root templates: `description.md`, `rule.md`, `test.md`, and `results.json`. Result outcomes: `passed`, `failed`, `blocked`, `pending-human`, or `not-run`; include every selected test.
