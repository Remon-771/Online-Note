# Testing and Acceptance

## Tools
Jest or Vitest + Supertest + `mongodb-memory-server` (use a real replica set for transaction tests) ; k6 or autocannon for load.

## Required test groups
1. Auth: register, duplicate email, login success/failure (same message), expired/tampered/`alg:none` token rejected, deleted user's token rejected.
2. RBAC matrix: for every route test anonymous, user, other user, admin.
3. Notes: CRUD ownership, cross-user access returns 404, admin read-all, admin cannot edit others' notes.
4. Users admin: create/update/delete, last-admin guard, cascade delete.
5. Pagination: default, max limit, invalid values, deterministic order across pages, empty page.
6. Injection: `{"$gt":""}` in login body/query is rejected; oversized body rejected.
7. Aggregation 1 and 2 against the seed data (50 users, 10 interests): correct groups/counts, single `aggregate()` call (spy assertion), author-post `$lookup` filters by membership, unassigned posts stay hidden, and the admin read bypass works.
8. Indexes: a test asserts the exact list of declared indexes in DATABASE_DESIGN; `explain("executionStats")` for list/read/catalog/group-feed queries shows IXSCAN (or MongoDB's index-only COUNT_SCAN for count queries), no COLLSCAN, and `totalDocsExamined` close to `nReturned` where the query shape permits.
9. Interest groups and feeds: Admin-only group creation, duplicate rejection, paginated catalog, user/admin join/leave validation, group feed authorization, post membership enforcement, admin read bypass on group pages, combined feed membership filtering/pagination, and indexed query plan.
10. Security headers, CORS (allowed vs blocked origin), rate limit returns 429.
11. Health endpoints: ready fails when DB is down.

## Load test (to answer "handle traffic")
State: Render plan, Atlas tier, dataset size (e.g. 100k notes), duration (5 min), concurrency steps (10/50/100 virtual users), mix (70% list notes, 20% read note, 10% write). Report p50/p95/p99, error rate, CPU/memory. Set SLO from the measured result; do not claim production capacity from local runs. Hashing is CPU-heavy: measure login throughput separately.

## Definition of done
All tests green; CI green; `npm audit` no high/critical; OpenAPI present; README with setup, env vars, seed, and the index/aggregation explanation; deployed smoke test passes (register -> login -> create note -> admin list -> posts lookup).
