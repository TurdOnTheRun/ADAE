# Acceptance Driven Agentic Engineering (ADAE)

- Organize the product as recursively nested `capabilities/`; no fixed epic or feature levels.
- Each node has `description.md` (purpose), `rules/` (constraints), `tests/` (acceptance), and optional `fixtures/`.
- Store each rule and acceptance test in its own Markdown file with a stable `id` in YAML frontmatter. Test IDs are unique; rule IDs repeat only to override an ancestor rule.
- Organize rules under `engineering/`, `interface/`, and `domain/` as needed. Interface includes shared accessibility conventions; acceptance tests verify concrete accessible behavior.
- Tests define behavior, scope, and interactions. Untested behavior is not promised; prohibitions require tests.
- Tests at any level can exercise its descendants together. Ancestor acceptance requirements still apply.
- Rules cascade. The nearest definition of the same rule ID wins; other rules accumulate.
- Tests link directly to separate fixtures using relative Markdown links; no per-test folders or symlinks. Store shared fixtures once at the nearest common ancestor. Keep generated evidence separate.
- Planning may change acceptance tests. Implementation must preserve them, including expected results and reference fixtures; changes require returning to planning.
- Agents own implementation-level unit tests in the codebase. Acceptance tests may require automated, agent, or human evaluation.
- Focus on developing correct features; production monitoring is outside scope.

The root `description.md`, `rule.md`, and `test.md` are templates for one capability description, one rule, and one acceptance test respectively.
