# Request efficiency and caching

## Priority order

1. Eliminate work: a purely presentational toggle, filter or sort over complete and current loaded data can run locally. Never download unbounded or unauthorized data just to avoid a request.
2. Deduplicate and batch equivalent work: share in-flight reads, cancel or ignore stale responses, reuse request-scoped lookup results and avoid repeated initialization. Do not reuse a snapshot across identities or beyond its validity boundary.
3. Optimize necessary work: project only needed columns, use bounded pagination and measured query plans, defer optional details, avoid redundant session writes without weakening expiration or revocation.
4. Cache only the remaining justified work, with explicit freshness, scope, invalidation and rollback. No new cache service or framework merely to meet a counter target.

## Local interaction contract

- Distinguish a local presentation change from fetching new authoritative state, changing authorization scope or performing a mutation. Only the first is normally eligible for a zero-request budget.
- For local tabs, selectors and filters, preserve unsaved drafts in memory, focus/keyboard semantics, responsive behavior, direct URLs and refresh/history behavior where relevant. Preserve submission locks, idempotency and error recovery. Avoid persistent client storage for sensitive drafts unless explicitly approved.
- Avoid unintended requests from observers, analytics, prefetch, polling, repeated asset loads or background initialization. Defer optional resources until needed; measure their initial cost separately. Do not suppress necessary telemetry or security checks to make a test pass.
- A local view is not proof of authorization. Every server read/write must still enforce current identity, scope and permission; revalidate at commit where the contract requires it. Cross-scope navigation must obtain authorized data. Do not treat session/browser caches as authorization or mutation receipts.

## HTTP cache contract

| Resource | Default approach |
| --- | --- |
| Allowlisted public static CSS, JS, fonts, images | Content-fingerprinted URL, direct static delivery, long freshness (for example one year) and immutable for successful responses. |
| Mutable public asset aliases | Short bounded freshness or revalidation according to update needs; ETag/Last-Modified when correct. Do not label mutable URLs immutable. |
| Authenticated HTML, sensitive media, private API responses, credentials and tokens | No shared cache; use private/no-store for sensitive responses unless a separately justified safe policy exists. |
| Mutations and receipts | Authoritative server processing and idempotency; never replay a cached success as proof of commit. |
| Missing assets and error responses | No immutable caching; prevent accidental negative caching where it can mask a deployment or recovery. |

Use a deployment-generated allowlist/manifest; build and validate before switching releases, never overwrite bytes under an existing content hash, retain older assets for active clients and rollback, and prune only with a bounded approved retention policy. Restrict static delivery to the exact public directory, disable executable handlers and directory listing there, verify MIME, compression for suitable types, origin/CDN cache keys and headers. Do not expose secrets, private files or directories. Avoid broad cache rules across dynamic routes or unrelated applications. Validate real HTTPS delivery; a 304 can still cost a server request and application work.

## Acceptance and measurement

Establish the baseline revision, workload, identity/scope, data volume, cache state and environment. Measure cold initialization separately from a warmed interaction. Count actual HTTP requests (including document, assets, API and redirects), bytes transferred, database commands (including auth, session writes and transactions), and user-visible interaction latency (p50/p95 with sample size). Distinguish browser cache hits, edge requests and origin invocations; traffic rate alone is not an HTTP request count. Compare equivalent workloads; separate observed measurements from estimates.

Synthetic example: a generic page shows two local views of already-loaded information. The baseline reloads the document on every tab click. The candidate switches locally and keeps drafts. Record browser network events for 20 alternating clicks after initialization. Expect zero HTTP requests attributable to the switches, zero corresponding SQL commands and no draft loss. Also verify the initial load, direct link, reload, keyboard navigation, error recovery and an authorized mutation against the actual integration. Test a permission revocation and a scope change as negative controls: the server must reject unauthorized operations and fetch required fresh data. Test warm and cold caches, changed content hashes, missing asset URLs and private response headers.

Set budgets per journey; the example's zero-request requirement does not apply to mutations or interactions that require fresh authoritative state. Do not block useful independent work because a measurement environment is missing; explicitly report the unverified gate and next test. Never claim measured gains based only on static inspection or passing unit tests.
