# CLAUDE.md — Secure Note-Taking Application

## 1. Mission and working mode

Build the Secure Note-Taking Application described by the approved project documentation and the original Backend Interview Task.

**Current instruction: documentation and planning only. Do not implement application code until the user explicitly authorizes implementation.**

Before any implementation:
1. Read this file and all relevant documents under `docs/`.
2. Read the original interview-task brief supplied by the user.
3. Produce a requirements-to-design mapping and identify unresolved decisions.
4. Do not silently invent requirements or change mandatory assignment constraints.
5. Ask for approval at the architecture and implementation gates.

## 2. Non-negotiable assignment constraints

- Database: MongoDB.
- ODM: Mongoose.
- Authentication: JWT.
- Passwords must be securely hashed; never store plaintext passwords.
- User role: create, update, delete and list only their own notes.
- Admin role: all User capabilities, plus add, remove, update and list users, and view all users' notes.
- Every REST API list operation must be paginated.
- Define indexes using Mongoose `schema.index()` so they are visible during review.
- Create only indexes justified by required query patterns; do not add speculative or redundant indexes.
- Interest grouping: use exactly one `collection.aggregate()` call for the specified grouped-by-interests view; do not use other methods in that operation.
- User posts: retrieve posts belonging to a particular user using a single aggregation pipeline containing `$lookup`.
- Keep Posts in a separate collection from Users.
- Owner-approved override (2026-12-03): interest-group posts are visible to group members; Admin may read every group. The original public-post behavior remains documented as superseded in `docs/03-requirements/ASSIGNMENT_CONSTRAINTS.md`.
- Owner-approved feed/UI update (2026-12-03): add a paginated combined feed limited to the authenticated user's memberships, including for Admin; use a shared composer restricted to those memberships. Keep the popularity grouping API for the assignment, but do not show a popularity section in the group UI.
- The frontend is functional; backend functionality, indexing and aggregation correctness take priority over visual polish.
- Do not replace MongoDB/Mongoose, JWT, or the required aggregation approaches with another technology or approach.

## 3. Hosting and deployment decisions

Approved initial hosting target:
- Frontend: Vercel.
- Backend REST API: Render.
- Database: MongoDB Atlas.
- Hosting strategy: free-tier-first, with a documented upgrade path.

Design the application to remain portable:
- Keep provider-specific configuration at the deployment boundary.
- Do not place business logic in Vercel- or Render-specific code.
- Use environment variables for configuration and secrets.
- Do not rely on ephemeral application filesystem storage for persistent data.
- Do not assume free services are continuously available, always warm, or suitable for production workloads.
- Handle backend cold starts and database connection lifecycle safely.
- Verify current provider plan limits, acceptable-use terms, regions, quotas and pricing before deployment; do not hardcode assumptions about free plans.

## 4. Architecture and code organization

Use a modular monolith unless an approved architecture decision says otherwise.

Keep responsibilities separated:
- Routes: URL and HTTP method mapping.
- Middleware: authentication, authorization, validation, rate limiting and request context.
- Controllers: HTTP request/response orchestration only.
- Services: business rules and use cases.
- Repositories/data-access layer: Mongoose queries and persistence.
- Models: schemas, validation and explicitly justified `schema.index()` declarations.
- Configuration: validated environment configuration.
- Shared infrastructure: logging, errors, database connection and health checks.

Do not put business logic or complex database queries in route handlers or controllers. Avoid unnecessary abstraction and avoid microservices unless a documented need is approved.

## 5. Security requirements

- Enforce authorization on the server for every protected operation.
- Enforce note ownership in the database query/update/delete condition; never rely only on a frontend check.
- Admin-only operations must verify the authenticated user's server-side role.
- Validate and normalize all input at trust boundaries.
- Use safe Mongoose query construction; do not pass untrusted objects directly into MongoDB filters or operators.
- Use an approved password-hashing algorithm and configuration (prefer Argon2id where supported; otherwise use a reviewed bcrypt configuration).
- Define JWT signing algorithm explicitly; validate signature, issuer/audience where configured, expiry and token purpose.
- Keep access tokens short-lived. If refresh tokens are implemented, document rotation, revocation, storage and replay handling.
- Never hardcode secrets, commit `.env` files, expose server secrets to the frontend, or log passwords/tokens.
- Configure HTTPS, restrictive CORS allowlists, security headers, request-size limits and rate limits.
- Apply CSRF protection if browser authentication uses cookies; document the chosen token transport and threat assumptions.
- Avoid leaking stack traces, internal identifiers or sensitive data in production error responses.
- Record security-relevant admin actions without logging secret values.
- Use least-privilege database credentials and restrict Atlas network access.
- Treat security controls as testable requirements, not checklist-only claims.

## 6. Database and query rules

- Design collections, fields, references and validation before implementing endpoints.
- Use Mongoose schemas and explicit `schema.index()` declarations.
- Every index must map to a documented query or aggregation access pattern.
- Document the reason, key order, uniqueness/sparsity/partial-filter options where relevant, and write/storage trade-off for each index.
- Validate important query plans with `explain("executionStats")`.
- Paginate every list endpoint, validate page/limit inputs, set a safe maximum page size, and use deterministic sorting.
- Prefer cursor pagination for large/changing datasets if justified; otherwise document the selected pagination approach.
- Do not create indexes on every field or add speculative indexes.
- Keep the assignment's exact aggregation constraints intact.
- Consider projection, bounded result sizes and query timeouts where supported.
- Never use unbounded collection reads for user-facing list endpoints.

## 7. Traffic, reliability and performance

- Establish workload assumptions before selecting numeric capacity targets.
- Define and test p50/p95/p99 latency, throughput, error rate and resource thresholds.
- Configure request timeouts, body-size limits and rate limits.
- Reuse a controlled MongoDB connection pool; do not open a new database connection per request.
- Handle database disconnect/reconnect and process shutdown safely.
- Keep application instances stateless so they can be replaced or scaled horizontally.
- Use shared storage for distributed rate limits or shared cache state if such features are introduced; do not rely on in-memory state across multiple instances.
- Add caching only when a measured use case and invalidation strategy justify it. Do not cache private notes in a shared/public cache.
- Design for Render free-service sleep/cold-start behavior and provider limits.
- Do not promise a particular RPS, concurrent-user count or availability level without load-test evidence and suitable paid infrastructure.

## 8. API and error standards

- Use consistent response and error formats.
- Validate route parameters, query parameters and request bodies.
- Use appropriate HTTP status codes.
- Avoid exposing whether another user's private note exists when that would reveal private information.
- Add request/correlation IDs and structured logs.
- Document endpoints in an OpenAPI specification.
- Version APIs if a breaking-change strategy is needed.

## 9. Testing and quality gates

Before marking a feature complete:
1. Unit tests pass.
2. Integration tests pass against a test database.
3. Authorization tests cover user, admin and cross-user access.
4. Validation and error-path tests pass.
5. Pagination and sorting tests pass.
6. Index definitions and query plans are reviewed.
7. Both required aggregation scenarios are tested against representative data.
8. Security checks and dependency scans pass.
9. No existing tests or required assignment behavior regress.
10. Documentation is updated.

Load tests must state the machine/service plan, dataset size, test duration, concurrency model and measured results. Do not present local benchmark results as production capacity.

## 10. Deployment rules

- Frontend deployment target: Vercel.
- Backend deployment target: Render.
- Database target: MongoDB Atlas.
- Separate development and production environment variables and database credentials.
- Never expose `MONGODB_URI`, JWT signing secrets or other server-only variables to frontend build variables.
- Add liveness/readiness health endpoints without leaking configuration.
- Use a production build and lockfile-based reproducible installation.
- Configure graceful shutdown and stop accepting new requests before closing database connections.
- Verify the deployed frontend's API base URL and exact CORS origin.
- Verify Atlas network access and database user permissions.
- Deploy only after CI checks pass.
- Document rollback and recovery steps.

## 11. Change control

Do not change any of the following without explaining the impact and obtaining approval:
- Required technology stack.
- User/admin permissions.
- Database collection responsibilities.
- Required aggregation constraints.
- Index strategy.
- Authentication/token design.
- Deployment provider or environment boundaries.
- Public API contract.

When requirements conflict, report the conflict and ask for a decision. Do not silently resolve it.

## 12. Definition of done

A deliverable is done only when its acceptance criteria, tests, security implications, documentation and deployment implications have been reviewed. A successful build alone is not proof of correctness or production readiness.
