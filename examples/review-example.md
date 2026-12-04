# Synthetic review example: N+1

A list endpoint loads N records and performs a separate lookup for each record. The approved contract requires identical results, filtering and tenant isolation.

**Baseline:** synthetic fixture with 1, 10 and 100 records. Expected records include missing optional details and records belonging to a different tenant. Measure actual database commands, not only mock calls.

**Hypothesis:** per-item lookups cause the measured query growth. Replace them with a bounded scoped batch without changing output or access control. Test ordering, missing details, tenant isolation and pagination.

**Acceptance:** no avoidable per-item growth within each bounded batch; equivalent output for all fixtures, no cross-tenant records, relevant regressions pass. Measure the actual before/after rather than asserting a fictional speedup.

**If the issue persists:** inspect bootstrap and serialization queries. If two consecutive attempts provide no new causal evidence, stop speculative edits and hand off a minimal trace and the next distinguishing observation.
