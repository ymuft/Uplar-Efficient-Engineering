---
name: uplar-efficient-engineering
description: Plan, implement and review software changes with measurable efficiency, maintainable architecture, root-cause debugging, regression protection and bounded AI-agent iteration. Use for executable changes, performance work, code reviews and repeated failures.
metadata:
  version: "1.2.0"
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
- Eliminate avoidable work before batching or caching: local presentation-only interactions over already-loaded data should not trigger HTTP, SQL or session writes. Preserve drafts, accessibility, direct links and failure behavior; fetch fresh authoritative data when the action requires it.
- Deduplicate requests, cancel or ignore stale responses, lazy-load expensive details and avoid unnecessary polling/recomputation. Reuse equivalent request-scoped data without extending authorization lifetime.
- Cache only with demonstrated need, scoped keys, invalidation, limits and safe rollback. Serve allowlisted public static assets directly with content-fingerprinted URLs and long immutable caching; keep mutable aliases revalidatable and errors out of immutable cache. Never make a browser cache authoritative for sensitive or mutable business data. See [request efficiency and caching](references/request-efficiency.md).
- Preserve authorization, tenant/scope isolation, input validation, CSRF protection where applicable, transactions, concurrency controls and idempotency. Never trade these for performance counters.
- Preserve precision, versioning, missing versus zero, and historical consistency where applicable. Do not invent defaults or silently drop records to pass tests.
- Keep logs and fixtures free of secrets and sensitive data; use controlled environments. See [engineering checks](references/engineering-checks.md) for relevant detail.

## 3. Anti-loop protocol
For defects, failed verification, repeated tool errors or review cycles, read [the anti-loop protocol](references/anti-loop.md) before the next correction.
- Establish an independent expected outcome and a minimal executable or observable reproduction on the affected path. Do not repair blindly when evidence is missing. For intermittent failures, use a bounded sampling plan.
- Keep an incident ledger: baseline, failure fingerprint, hypotheses, predicted observations, attempts, evidence and budget. Resume it after context loss, review or agent handoff.
- Test the most discriminating hypothesis first; prefer read-only investigation. Each correction must target a causal mechanism, preserve unrelated work and have a reversible diff.
- Stop speculative edits after two consecutive failed corrections without material causal evidence. After three failed corrections in total, require a diagnostic review and an explicitly renewed bounded budget before any further correction. Neither rule resets on wording, agent or superficial state changes.
- Detect repeated failing commands, repeated state, alternating fixes and repeated review findings; redirect to a distinct diagnostic or mark the affected scope blocked. Do not retry deterministic errors unchanged. Bound transient retries separately.
- Prove the original defect on the baseline and its resolution on the final candidate where feasible. Check the actual affected path, negative controls and relevant regressions; preserve assertions, tolerances, permissions and independent expected outputs. Do not treat mocks, stale builds or successful commands as proof of behavior.
- When stopping, preserve the ledger and reproducer, undo only your own failed hunks when safe, and state the missing evidence or decision and next discriminating test. Continue independent work; never conceal a blocker or silently expand scope.

## 4. Review and quality gate
- Review actual diff and relevant surrounding code. Check correctness, regression risk, maintainability, security, scaling, data integrity, failure handling and unauthorized scope changes.
- Run applicable lint, unit, integration and end-to-end checks on the final candidate; include negative paths, unchanged flows, missing data and growing volume. Use independent expected outputs for calculations; mocks do not establish real integration behavior.
- Compare before/after under equivalent conditions. For database work, inspect actual commands and plans where relevant; for UI, inspect real journeys and network/render behavior. For a purely local interaction, enforce a journey-specific zero-request regression budget after initialization; measure cold/warm loading separately and verify required server-side actions still execute. Do not run saturation tests in production without an authorized controlled plan.
- Classify confirmed findings by severity and supply file/line, evidence, impact and acceptance test. Separate observations from hypotheses and optional improvements. Do not invent defects to fill a review.
- Block acceptance for material correctness, security, integrity or required verification gaps. Continue independent work when only a specific scope is blocked. No deploy or irreversible action without authorization and applicable gates.

## 5. Handoff and continuous improvement
Report baseline/commit and scope, relevant files, verified findings, tests actually run, before/after evidence or estimates, risks, rollback and unverified items. Distinguish implemented, verified, blocked and approved for release. Never claim access, measurements, approval or publication that did not occur.

For recurring failures, propose a generalizable skill rule with a synthetic example and a verification method. Record the change in the changelog; keep project-specific rules local. Avoid expanding the skill for one-off exceptions.
