# Project agent instructions

<!-- Template: copy this section into the adopting project's AGENTS.md. Replace placeholders before use; they are not executable commands. -->

## ADAE

- Specification: `spec/`. Results: `.adae/runs/<run-id>/`; exclude runs from Git.
- Follow the planning → implementation → evaluation → completion flow in <path to ADAE.md>.
- Planning may revise the specification; implementation preserves it except for capability lifecycle updates. Commit and push completed planning sessions.
- Setup: <dependency/service setup commands, required environment variables, and fixture preparation; no secrets>.
- Working directory: <repository-relative directory for commands>.
- Automated suite: <one command covering automated acceptance tests and reporting their IDs>.
- Report: <machine-readable format and output path; how acceptance IDs map to executable results>.
- Development gate: <command for unit tests, lint, typecheck, and other required checks; may be the suite command>.

| Gate | Environment/setup | Evaluation command and report location |
| --- | --- | --- |
| `dev` | <local development environment> | <command; output path> |
| `test` | <integration/test environment> | <command; output path> |
| `prod` | <release verification environment> | <command; output path> |

Gates are cumulative. Required criteria without valid passes block acceptance; later criteria may be deferred. Human criteria require an explicit verdict. Commands evaluate readiness; they do not authorize deployment.
