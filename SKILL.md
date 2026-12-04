---
name: uplar-efficient-engineering
description: Plan, implement and review software changes with measurable efficiency, maintainable architecture, root-cause debugging, regression protection and bounded AI-agent iteration. Use for executable changes, performance work, code reviews and repeated failures.
metadata:
  version: "1.0.0"
---

# Uplar Efficient Engineering

Preserve correctness, security and approved behavior. Optimize with evidence; do not add complexity to solve hypothetical problems. Follow the project's authoritative contracts and higher-priority instructions.

## 1. Establish scope and baseline
- Read project instructions, current code, relevant contracts, migrations and tests. Locate existing implementations and inspect the current diff; do not overwrite concurrent work.
- Identify affected journeys, boundaries, dependencies and invariants, including users who do not use the changed feature.
- Define observable acceptance criteria. For defects, reproduce current versus expected behavior using minimal representative input; record the baseline revision and environment.
- Define relevant budgets for SQL/database commands, HTTP requests, returned rows, payload, latency, memory, CPU, rendering and recomputation. Measure where practical; label estimates and distinguish logical calls from engine counters.
- Choose the smallest coherent change that preserves extension points justified by actual requirements. Do not introduce dependencies, services, generic layers or rewrites by default.

## 2. Implement for correctness and scale
- Keep one authoritative implementation of each domain rule. Separate stable contracts, configurable data and presentation; avoid duplicated formulas and hardcoded operational values.
- Keep schema creation, structural introspection and migration out of verified normal request paths; legacy exceptions must be explicit, bounded and tested. Never hide schema failures.
- Avoid preventable N+1, unbounded collections, repeated data access, unnecessary global initialization and hidden writes on reads. Use stable pagination, bounded batches, explicit projections and indexes justified by query plans and cardinality.
- Deduplicate requests, cancel or ignore stale responses, lazy-load expensive details and avoid unnecessary polling/recomputation. Preserve revalidation and user-visible behavior.
- Cache only with demonstrated need, scoped keys, invalidation, limits and safe rollback. Never make a browser cache authoritative for sensitive or mutable business data.
- Preserve authorization, tenant/scope isolation, input validation, CSRF protection where applicable, transactions, concurrency controls and idempotency. Never trade these for performance counters.
- Preserve precision, versioning, missing versus zero, and historical consistency where applicable. Do not invent defaults or silently drop records to pass tests.
- Keep logs and fixtures free of secrets and sensitive data; use controlled environments. See [engineering checks](references/engineering-checks.md) for relevant detail.

## 3. Anti-loop protocol
- Reproduce the issue and isolate the divergent layer before editing. Add a regression test that fails for the correct reason when feasible; otherwise record an equivalent independent reproduction or explain the limitation.
- State a falsifiable hypothesis, predicted observation and a bounded change. Change one causal factor at a time; preserve the original baseline and independent expected result.
- Run the reproduction and relevant regressions. Record the observation and what it proves or rules out. A passing test is insufficient if it no longer verifies the original requirement.
- After two consecutive correction attempts without new causal evidence, stop speculative edits. Revert only your own failed changes where safe, preserve evidence and report the blocker. Resume only with a materially new observation, input, or approved contract clarification.
- Never weaken assertions, expand tolerances, edit fixtures or expected results, bypass validation, or catch-and-ignore errors just to make tests pass. Legitimate contract changes need independent justification and appropriate approval.
- Do not transfer an unresolved task to another agent without the baseline, reproduction, attempts, diffs, observations and next discriminating test. See [anti-loop protocol](references/anti-loop.md).

## 4. Review and quality gate
- Review actual diff and relevant surrounding code. Check correctness, regression risk, maintainability, security, scaling, data integrity, failure handling and unauthorized scope changes.
- Run applicable lint, unit, integration and end-to-end checks; include negative paths, unchanged flows, missing data and growing volume. Use independent expected outputs for calculations; mocks do not establish real integration behavior.
- Compare before/after under equivalent conditions. For database work, inspect actual commands and plans where relevant; for UI, inspect real journeys and network/render behavior. Do not run saturation tests in production without an authorized controlled plan.
- Classify confirmed findings by severity and supply file/line, evidence, impact and acceptance test. Separate observations from hypotheses and optional improvements. Do not invent defects to fill a review.
- Block acceptance for material correctness, security, integrity or required verification gaps. Continue independent work when only a specific scope is blocked. No deploy or irreversible action without authorization and applicable gates.

## 5. Handoff and continuous improvement
Report baseline/commit and scope, relevant files, verified findings, tests actually run, before/after evidence or estimates, risks, rollback and unverified items. Distinguish implemented, verified, blocked and approved for release. Never claim access, measurements, approval or publication that did not occur.

For recurring failures, propose a generalizable skill rule with a synthetic example and a verification method. Record the change in the changelog; keep project-specific rules local. Avoid expanding the skill for one-off exceptions.
