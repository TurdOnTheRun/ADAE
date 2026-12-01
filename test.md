---
id: <stable-unique-test-id>
evaluator: automated
required_from: dev
---

# <Acceptance test name>

<!-- Copy directly to tests/<descriptive-name>.md. Planning may change this specification; implementation must preserve it and its expected results and reference fixtures. -->

<!-- Evaluator: automated = runner decides; agent = evaluation agent judges evidence; human = person judges. Automated code references this ID through runner metadata; multiple executable tests may share it. -->

<!-- required_from: dev (default), test, or prod. Gates are cumulative; later requirements do not block earlier gates. Deferral is not a pass. -->

## Requirement

<The behavior or property that must hold.>

## Setup

<Starting conditions and fixtures. Use relative Markdown links to the owning capability's fixtures/ or a shared ancestor's fixtures/; do not duplicate assets.>

## Action

<Steps to exercise the behavior, including the interface used.>

## Expected Result

<Observable pass/fail criteria, including thresholds or tolerances where relevant.>

## Evaluation

<How the declared evaluator determines pass/fail and what evidence is required. Automated acceptance passes only when every mapped test executes and passes. Store outcomes and evidence separately; human evaluation remains pending until performed.>
