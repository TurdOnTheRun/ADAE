# Acceptance Driven Agentic Engineering (ADAE)

- Organize the product as recursively nested `capabilities/`; no fixed epic or feature levels.
- Each node has `definition.md` (purpose), `rules.md` (constraints), and `tests/` (acceptance).
- Tests define behavior, scope, and interactions. Untested behavior is not promised; prohibitions require tests.
- Tests at any level can exercise its descendants together. Ancestor acceptance requirements still apply.
- Rules cascade. The nearest definition of the same rule ID wins; other rules accumulate.
- Keep rule headings as a checklist. Mark sections `Inherit`, `Not applicable`, `Undecided`, or `Agent decides` when appropriate.
- Give each acceptance test a folder containing `tests.md` and any private fixtures. Reference shared fixtures with relative Markdown links; no symlinks or duplicated assets.
- Store shared fixtures at the nearest common ancestor. Keep generated evidence separate.
- Agents own implementation-level unit tests in the codebase. Acceptance tests may require automated, agent, or human evaluation.
- Focus on developing correct features; production monitoring is outside scope.

The root `definition.md`, `rules.md`, and `tests.md` are reusable templates.
