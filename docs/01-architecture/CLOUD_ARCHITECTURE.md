# Cloud Architecture

**Decision status:** Approved baseline  
**Deployment target:** Vercel + Render + MongoDB Atlas  
**Strategy:** Free-tier-first; upgrade when measured needs or provider limits require it.

## 1. System topology

```mermaid
flowchart TD
    U[Browser / API Client] -->|HTTPS| V[Vercel - Frontend]
    V -->|HTTPS REST API| R[Render - Node.js API]
    R -->|TLS connection| M[(MongoDB Atlas)]
    R -. optional, only if justified .-> C[(Managed Redis)]
    G[GitHub Repository] -->|Frontend build/deploy| V
    G -->|Backend build/deploy| R
    R -->|Structured logs / health metrics| O[Provider Logs and Monitoring]
```

## 2. Component responsibilities

### Vercel — frontend
- Hosts the frontend application and static assets.
- Provides HTTPS and edge delivery features according to the selected plan.
- Stores only public frontend configuration, such as the API base URL.
- Must never receive database credentials, JWT signing secrets or other backend secrets.
- Calls the Render API over HTTPS.
- Uses an exact production origin in the backend CORS allowlist.

### Render — backend
- Hosts the REST API process.
- Owns authentication, authorization, business logic and database access.
- Exposes only documented API and health-check routes.
- Uses environment variables for secrets and runtime configuration.
- Must be stateless across restarts and instances.
- Handles cold starts, graceful shutdown and MongoDB reconnection.
- Does not use its local filesystem as durable application storage.

### MongoDB Atlas — database
- Stores Users, Notes and Posts in separate collections.
- Is accessed only by the backend using a least-privilege database user.
- Uses TLS for connections.
- Restricts network access to the extent supported by the chosen hosting plan and deployment arrangement.
- Has backups and recovery configured according to plan availability; verify free-tier backup limitations before relying on them.

### Optional Redis
Redis is not part of the mandatory assignment stack and must not be introduced by default. Consider a managed Redis-compatible service only if a measured requirement needs shared rate-limit state, caching or coordination. It must not become the source of truth for notes, users or posts.

## 3. Request flow

1. Browser loads the frontend from Vercel.
2. Frontend sends an HTTPS request to the Render API.
3. Backend applies request-size limits, CORS, rate limiting and input validation.
4. Authentication middleware validates the JWT.
5. Authorization middleware/service checks role and resource ownership.
6. Controller invokes a service.
7. Service uses the repository/data-access layer.
8. Mongoose executes a bounded, indexed query or the specifically required aggregation.
9. Backend returns a consistent response and logs a correlation ID.

## 4. Logical application architecture

Use a modular monolith:

```text
src/
  config/
  routes/
  middleware/
  modules/
    auth/
    users/
    notes/
    posts/
    interests/
  database/
  shared/
    errors/
    logging/
    validation/
  app.*
  server.*
```

The exact file extensions and framework should be finalized in the technology decision record. This is a logical structure, not permission to begin coding.

## 5. Data collections

- `users`: identity, password hash, role, profile and interests.
- `notes`: note content and owner reference.
- `posts`: post content, author reference and one interest-group name; feeds are membership-protected with an Admin read bypass.
- Optional persisted refresh-token/session records only if the approved token lifecycle requires them.

The assignment requires Posts to be separate from Users. Define the exact fields, references, validation and deletion behavior in the database design before implementation.

## 6. Environment boundaries

- Development: local application and a dedicated development database.
- Production: Vercel production frontend, Render production API and a production Atlas database.
- Never reuse production credentials in development.
- Preview deployments must not automatically receive production secrets or production database write access.

## 7. Availability and scaling assumptions

The free-first deployment is suitable for development, demonstration and low-volume evaluation, subject to current provider terms and limits. It is not an availability guarantee.

Render free web services may sleep when idle and can have cold-start delays. Free database tiers have storage, throughput, backup and connection limitations. Verify current limits before deployment.

Keep the API stateless and configuration-driven so a later move to a paid Render instance, another compatible Node.js host, or a larger Atlas cluster does not require business-logic changes.

## 8. Security boundaries

- Only the backend connects to MongoDB.
- Frontend bundles contain no server secrets.
- Atlas credentials are least-privilege and environment-specific.
- CORS allows only known frontend origins.
- User note queries enforce ownership in the database condition.
- Admin access is checked server-side on every privileged operation.
- Logs exclude passwords, authorization headers, JWTs and note contents unless a separately approved privacy design requires otherwise.

## 9. Architecture decisions requiring confirmation before implementation

- Frontend framework and version.
- Backend framework and version (Express is a reasonable REST option, but confirm).
- JWT transport: Authorization header or secure cookie model.
- Access/refresh token policy.
- Pagination approach: offset or cursor per endpoint.
- Whether Redis is actually needed.
- Atlas region and Render region compatibility.
- Backup and recovery plan available under selected plan.
- Target workload and performance SLOs.
