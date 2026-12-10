# Engineering checks

Apply only checks relevant to the change. Budgets are journey-specific; there are no universal query or latency limits.

| Area | Inspect | Evidence |
| --- | --- | --- |
| Architecture | Existing contracts, duplication, dependency direction, change scope | Trace one rule from inputs to outputs; justify new abstractions |
| Data access | Request bootstrap, metadata/DDL, N+1, indexes, cardinality, bounded batches | Query counts at increasing volumes; representative plans |
| API | Authorization, validation, deterministic pagination, payload, idempotency | Integration tests, unauthorized/negative paths, real request trace |
| Frontend | Duplicate requests, stale responses, render work, loading and failure states | Network trace and journey tests; preserve approved UI |
| Cache | Key scope, revision/permissions, invalidation, TTL, limits, races | Freshness and isolation tests; safe fallback |
| Calculations | Units, precision, missing/zero, scenario/version independence | Independent oracle, boundary cases, reconciliation |
| Import/export | Transactions, duplicates, rollback, size limits, consistent source | Repeat import, invalid batch, parity with canonical results |
| Deployment | Migration preflight, permissions, reversibility, backups where relevant | Verified gates and explicit authorization |

## Practical patterns

- Map the entire route (bootstrap → auth → service → data → response). Count metadata and transaction commands as well as business queries. Logical mock calls are not engine counters.
- Replace per-item lookups with bounded batches where valid. JOIN is not an automatic improvement: examine selectivity, cardinality, indexes, write cost and duplicates. EXPLAIN ANALYZE may execute a query; use it safely in a controlled environment.
- Avoid schema inspection and DDL on verified normal paths; perform migrations/preflight explicitly. Do not remove checks without guaranteeing equivalent integrity.
- GET should not perform dispensable business writes, cleanup or rebuilds. Moving cleanup requires preserving validity on every read/write path; avoid silently changing expiry or concurrency semantics.
- Use stable pagination at the data source, preserve filters and direct links. Do not fetch an entire dataset just to paginate in the browser.
- Load details only when needed. Combine calls only when it reduces work without excess payload. Keep authoritative state on the appropriate backend.
- Generate and validate media outside public request paths when appropriate, preserve safe paths and fallback. Do not weaken traversal or symlink protections.
- Compare before/after with the same data scale, cache state, concurrency, hardware and measurement method. Report environment and limitations; never claim causation from correlation alone.
- Preserve necessary locks, authorization checks and validation even if they increase counters. A justified measured exception is better than an arbitrary target.
- Queues, shared cache and new services need demonstrated demand, durability, idempotency, bounds, monitoring, failure recovery, security and rollback. Simpler synchronous work may be preferable.

## Request elimination and cache delivery

Use [request efficiency and caching](request-efficiency.md) when changing navigation, read paths, HTTP delivery or caching. Eliminate unnecessary work first; measure the complete journey and preserve authoritative boundaries. A 304 saves response bytes but may still invoke the origin and application. A cache hit does not prove the request was unnecessary.
