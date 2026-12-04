# Anti-loop protocol — evidence-driven convergence

Use for debugging, failed acceptance checks, repeated tool failures and review/fix cycles. This is a decision procedure, not a mandatory ceremony for every successful edit. Follow project constraints and authorization. The goal is to resolve the requirement with the least justified work, not to maximize iterations or stop at the first difficulty.

## 1. Establish a stable incident

Before a corrective edit, record the requirement, independent expected outcome, baseline revision and dirty-worktree state, environment and original failure. Obtain a minimal reproducer that observes the real affected path; capture command or steps, input, actual output and the acceptance predicate. If reproduction is unavailable, investigate read-only or ask for the one missing input; do not guess a patch. For intermittent failures define the sample size, conditions and success criterion before sampling; a single green run is not proof.

Assign a stable failure fingerprint: violated contract, affected operation/path, representative input, failure class and normalized observation. Strip only proven incidental details (timestamps, random IDs, irrelevant formatting). Preserve raw evidence separately. A changed message, filename, agent or symptom location is not automatically a new incident. Split incidents only with evidence of an independent cause; retain the parent budget if unresolved.

Keep a compact ledger in the task context or an approved local artifact. On long or multi-agent tasks persist it in a project-approved location; never write secrets or private observations to a public repository. Recover it before continuing after compaction, restart or handoff.

## 2. Diagnose before correcting

1. Trace backward from the first observable contract divergence through the relevant boundaries. Compare with a known-good path, previous revision, configuration or independent oracle when available. Separate input/data, domain logic, state, integration, environment and presentation failures.
2. List plausible competing causes only as needed; rank by evidence and test cost. Specify what observation would distinguish or disprove the leading hypothesis. Prefer inexpensive, read-only tests, focused instrumentation, or bisection when there is a known good/bad boundary.
3. Run that diagnostic and record the result. A negative result that actually excludes a cause is useful progress. More logs, changed output, green unrelated tests, edits or time spent are not progress unless they answer a causal question.
4. If the evidence supports a repair, take a reversible checkpoint of your own diff and implement the smallest coherent correction. Keep unrelated files, parallel edits and baseline expectations intact. A multi-file change can be appropriate when one causal mechanism crosses a boundary.
5. Re-run the original reproduction and required focused regressions on the candidate. Record the observation and decide whether to verify, diagnose, or stop. Remove temporary instrumentation unless justified as production telemetry.

## 3. Bound attempts and detect stagnation

A correction attempt is a coherent change intended to resolve the incident followed by observation, including a failed patch reverted before completion. A failed attempt leaves the original acceptance predicate unsatisfied or introduces a blocking regression. Do not count routine successful implementation steps, controlled read-only diagnostics, or planned samples of a flaky test as corrective attempts.

| Trigger | Required response |
| --- | --- |
| First failed correction | Record result, update or reject hypothesis, run a distinguishing diagnostic before another edit. |
| Two consecutive failed corrections without material causal evidence | Freeze corrective edits. Reassess with a different evidence source or report blocked. |
| Three failed corrections in total, even with progress | Freeze corrective edits and perform a diagnostic review: examine contract, architecture, dependencies, remaining hypotheses and diff. Require explicit renewed bounded budget from the responsible reviewer/owner before further correction; no automatic fourth attempt. |
| Identical deterministic command/tool error | Inspect arguments, prerequisites, permissions and result; do not repeat unchanged. If an equivalent failing call recurs, stop that path and choose a distinct diagnostic or report blocked. |
| Transient failure with a documented retry policy | Follow the tool/project policy; otherwise allow at most two additional safe retries with bounded backoff where supported. Retry only read-only/idempotent actions or writes with verified idempotency. Stop if the cause is permanent or outcome of a write is unknown; reconcile first. |
| A → B → A state or alternating patches/findings | Compare diffs, invariant and fingerprints. If no verified progress, stop corrective edits immediately; investigate shared cause or contradictory requirements. |
| Same review finding returns | Reopen its existing incident; do not create a fresh budget. Require an acceptance check that exercises that finding. |
| Missing authority, access, dependency or contradictory contract | Block the affected action. Record the precise missing prerequisite or decision; continue only independent authorized work. |

Track consecutive no-evidence failures and total failed corrections separately. A materially new causal observation resets the consecutive counter, not the total. After a freeze, read-only diagnosis remains permitted within its budget. Resume after a stagnation freeze only when a material observation changes the next experiment; a total-cap freeze also requires the approved renewal above. A renewal preserves the full history and adds a finite allowance, not an unlimited reset.

Set a finite diagnostic and verification budget when work is nontrivial (time, tool calls, experiments or resource cost as appropriate). Use project/owner limits; if none are provided choose and record a reasonable finite bound. Do not invent elapsed time or measurements. When the bound is reached, stop the affected phase, report progress and obtain an authorized new bound if needed. Do not let diagnostics become a new loop.

Progress means an independent acceptance predicate is satisfied, a causal hypothesis is falsified by an informative observation, a boundary is localized, or a genuine blocker is resolved. Repeating a known result with equivalent input and state is not progress. A relevant revision, input, or environment change must be recorded before rerunning a check.

## 4. Prevent false success

- Establish the expected output from the contract, independent oracle, accepted reference or explicit owner decision, not from the implementation under test.
- When feasible demonstrate the regression check fails for the intended reason on the unchanged baseline and passes on the final candidate (use an isolated checkout or safe equivalent). Use a negative control that would fail if the repair were absent or the relevant invariant violated. Do not temporarily remove safeguards in production.
- Exercise the actual user/API/data path, correct revision/build/configuration and relevant persistence boundary. Verify that the test reached the intended code, not a mock, stale bundle, fallback, skipped assertion, or unrelated success path.
- Run focused regression checks and the required broader checks after the last relevant edit. Record command, exit status, meaningful output, candidate revision/diff and environment. Reuse trustworthy evidence only for the identical candidate and applicable environment; invalidate affected evidence after changes. A command exit code alone cannot establish correctness.
- Never weaken tests, widen tolerances, alter expected values, remove validation, swallow errors or substitute fixtures just to pass. A legitimate contract change requires independent justification and the appropriate approval; review it separately.
- Verify rollback in a safe environment when deployment, migration or destructive state changes are involved. A script that merely parses or exits successfully is not proof that previous behavior/data can be restored. Do not perform production rollback without authority.
- If a check cannot be executed, mark the corresponding acceptance claim unverified. Do not relabel partial verification as full success.

## 5. Review and handoff

For material defects or risky changes, prefer a fresh reviewer when available: first check requirement/contract compliance, then engineering quality and regression risk. Give the reviewer the baseline, final diff, acceptance predicate and raw evidence; do not steer the verdict. Without an independent reviewer, disclose self-review and do not claim independence. Recheck changed areas after a correction, not unrelated work indefinitely.

- **Blocker:** material security/data-integrity failure or an essential acceptance gate that cannot be established.
- **High:** reproducible functional regression, serious scalability issue or contract violation.
- **Medium:** bounded reliability/maintainability issue with concrete impact.
- **Low:** minor issue; avoid blocking on stylistic preferences without a project standard.

Severity depends on impact and likelihood. Separate confirmed findings, hypotheses and optional improvements. Include file/line or reproducer, evidence, impact and acceptance criterion. No invented defects or forced review findings. Each repeated finding reuses its original incident and budget.

At a freeze, preserve evidence and the original reproducer. Undo only your own unsuccessful hunks where safe; never reset a shared worktree or erase unrelated work. If safe rollback is uncertain, leave the diff identified and report it. Finish independent work where possible. The responsible reviewer can accept limited scope but cannot convert missing verification into evidence.

### Compact ledger / handoff

```text
Incident ID / fingerprint / parent:
Requirement / independent expected output:
Baseline / candidate / environment / dirty state:
Reproduction / actual observation:
First divergence / competing hypotheses:
Attempt # | hypothesis | predicted observation | diff/check | result | evidence:
No-evidence streak / total failed corrections / remaining budget:
Diagnostic and verification budget / evidence locations:
Checks passed, failed, not run / actual affected path:
Confirmed findings / unresolved hypotheses:
Current diff / safe rollback:
Next discriminating observation / decision or prerequisite:
State: investigating | correcting | verifying | verified | blocked
Release authorization: not requested | pending | approved (separate from verification)
```

## 6. Evaluate the protocol

Use [synthetic scenarios and scoring](../evals/anti-loop-cases.md) to check both false success and false stoppage. A textual skill can guide behavior; it cannot enforce counters or inspect trajectories automatically. Integrate with existing runtime budgets or structured logs only where available and authorized. Do not install a new orchestration service merely to implement these instructions.

## Design references

Original synthesis; not copied skill text. These public projects inform distinct mechanisms:
- [Superpowers — systematic debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md): staged causal investigation and escalation after repeated repair failures.
- [Superpowers — verification before completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md): evidence tied to completion claims.
- [Matt Pocock — diagnosing bugs](https://github.com/mattpocock/skills/blob/main/docs/engineering/diagnosing-bugs.md): short reproducible feedback loops and discriminating hypotheses.
- [OpenHands — stuck detector](https://github.com/OpenHands/software-agent-sdk/blob/main/openhands-sdk/openhands/sdk/conversation/stuck_detector.py): repeated actions, alternating patterns and no-progress detection; this protocol adds semantic progress and false-positive guards.
- [Break AI fix loops — community skill](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/break-ai-fix-loops/SKILL.md): stable failure signatures, real-path proof, negative controls and rollback verification.
- [Superpowers — writing skills](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md): evaluate instructions against representative pressure scenarios, not prose alone.

The numerical limits and renewal semantics here are explicit design choices, not universal empirically optimal thresholds. Review them against agent trajectory evaluations before changing them.
