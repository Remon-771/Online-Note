# Security Design (each line must have a test)

## Authentication
- Password hashing: Argon2id (OWASP minimum m=19 MiB, t=2, p=1; tune to Render memory) or bcrypt cost >= 12 if argon2 fails to build. Never log or return hashes.
- Password policy: min 10 chars, max 128, check against a small common-password list.
- JWT: HS256 (explicit `algorithms: ['HS256']` on verify), secret >= 32 random bytes from env, `sub`, `iat`, `exp`, `iss`, `aud`, `jti` claims. Access token lifetime 15-30 min. No role inside the token; role loaded from DB each request.
- Token transport (DECISION): default = `Authorization: Bearer` header, token kept in memory (lost on refresh -> re-login) — avoids CSRF and cross-site cookie problems between Vercel and Render domains. Optional upgrade: httpOnly refresh cookie with rotation (needs a refresh_tokens collection + TTL index, which must be justified as an extra index).
- Login: same error for unknown email/wrong password; run a dummy hash when email not found (timing); rate limit by IP + email.

## Authorization
- Middleware `requireAuth`, `requireRole('admin')`; ownership in query conditions (see RBAC matrix). Test every route with: no token, user token, other user's token, admin token.
- Load role and interest-group memberships from the database for each authenticated request. Do not trust client-supplied membership when reading or creating posts.
- Group feeds are membership-protected; Admin has an explicit read-only bypass. Creating a post always requires the author to belong to its selected group.
- The combined `/posts/feed` query takes memberships only from the database-backed authenticated user; ignore/reject any client attempt to supply group filters. Admin sees only their own joined groups in this personalized feed.
- Posts without an assigned group are archived and must not appear in user or Admin feed responses.

## Input and injection
- Schema validation on body/query/params; reject unknown keys; coerce and bound `page`/`limit`.
- `express-mongo-sanitize` (or equivalent) + never pass raw `req.query/body` into filters; validate ObjectIds.
- Body size limit 10-100kb; escape output on the frontend (React escapes by default; never `dangerouslySetInnerHTML`).

## HTTP hardening
- `helmet`; HTTPS only (HSTS); CORS allowlist from `FRONTEND_ORIGINS`, no wildcard; `x-powered-by` off; `trust proxy` set correctly for Render.
- Rate limits: global 100 req/15 min/IP; auth routes 5-10/15 min; admin routes separate. Single instance -> in-memory store is OK; document that multi-instance needs a shared store.
- Generic 500 errors, no stack traces in production; request ID on every response.

## Data and operations
- Least-privilege Atlas user; TLS; IP allowlist where possible; separate dev/prod DBs.
- Secrets only in env; `.env.example` committed; secret scanning in CI; `npm audit` in CI.
- Logs (pino): structured, redact `authorization`, `password`, `token`, note content.
- Audit log for admin actions and login failures.
- Graceful shutdown (SIGTERM): stop listening, drain, close Mongoose.

## Frontend security
- No secrets in bundle; token in memory; auto-logout on 401; CSP set at Vercel (`vercel.json` headers); no tokens in URLs or console.
