# Anti-loop protocol

## Diagnostic record

| Field | Required content |
| --- | --- |
| Baseline | Commit, environment and relevant configuration |
| Reproduction | Minimal steps/input, actual output and independent expected output |
| First divergence | Layer, file/line, contract and evidence |
| Hypothesis | Causal explanation plus observation that would falsify it |
| Attempt | Bounded diff, command/test and result |
| Next decision | New evidence, rollback, focused test or blocker |

New evidence changes the diagnosis or rules out a plausible cause. Re-running the same test, changing wording, switching agents or seeing the same failure again does not count as new evidence by itself.

## Stop rule

Two consecutive correction attempts without materially new causal evidence trigger a stop to speculative edits, not a halt to all project work. Preserve the original reproducer, record attempted changes and outcomes, and revert only your own unsuccessful edits if safe. Report what input, permission, contract clarification or targeted observation is necessary. Resume when the missing evidence arrives. Do not reset the counter by switching agents, renaming the task, or altering test expectations.

## Review decisions

- **Blocker:** verified material security/data-integrity failure or an essential acceptance gate that cannot be established.
- **High:** reproducible functional regression, serious scalability issue or contract violation.
- **Medium:** bounded reliability/maintainability issue with concrete impact.
- **Low:** minor issue; avoid blocking on stylistic preferences without a project standard.

Severity depends on impact and likelihood; label uncertain findings as hypotheses, not defects. Each actionable finding includes file/line or reproducer, causal evidence, impact and acceptance criterion. A review with no confirmed findings may say so while listing coverage limitations.

## Handoff template

```text
Baseline / scope:
Actual vs expected:
Reproducer / command:
First divergence and evidence:
Attempts and observations:
Confirmed findings / unresolved hypotheses:
Tests passed, failed, not run:
Current diff / rollback:
Decision needed / next discriminating test:
Release status:
```
