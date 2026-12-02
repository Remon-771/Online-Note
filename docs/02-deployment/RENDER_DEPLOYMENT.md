# Render Backend Deployment Specification

## 1. Responsibility

Render hosts the Node.js REST API. MongoDB Atlas is the persistent database.

## 2. Service configuration

- Create a Web Service from the approved GitHub repository.
- Select the backend root directory if using a monorepo.
- Configure build and start commands for the selected runtime.
- Use a committed lockfile and reproducible install.
- Bind the HTTP server to the port supplied by the platform environment.
- Listen on the appropriate network interface (`0.0.0.0`) where required by the platform.
- Configure a health-check path that does not expose secrets or internal diagnostics.

## 3. Runtime requirements

- Validate required environment variables at startup.
- Fail safely with a clear startup error if required configuration is missing.
- Establish a controlled Mongoose connection lifecycle.
- Do not create a new MongoDB connection per request.
- Handle transient database disconnects without uncontrolled retry storms.
- Implement graceful shutdown: stop accepting new requests, finish or time out in-flight work, close database connections and exit.
- Keep the service stateless; do not store user uploads or durable data on the ephemeral local filesystem.
- Configure request timeouts and maximum request body size.

## 4. Free-tier cold starts

If the selected Render plan sleeps when idle:
- The first request after inactivity may be delayed.
- The frontend should present a suitable loading/retry state.
- API clients should use bounded timeouts and carefully limited retries.
- Do not retry non-idempotent writes automatically unless an idempotency design exists.
- Do not claim always-on or low-latency availability on a sleeping free service.

## 5. Environment variables

Set server-only secrets in the Render dashboard:
- `NODE_ENV`
- `PORT` (use the platform-provided value; do not assume a fixed port)
- `MONGODB_URI`
- `JWT_ACCESS_SECRET` or the approved signing-key configuration
- Other token, cookie, CORS and logging configuration required by the approved design.

See `ENVIRONMENT_VARIABLES.md`. Never commit real values.

## 6. CORS

Allow only the approved frontend origins:
- Production Vercel origin.
- Explicitly approved development/preview origins as needed.

Do not reflect arbitrary origins. If cookies are used, configure credentials and CSRF protection consistently.

## 7. Health checks

Define:
- Liveness: process is alive and event loop can respond.
- Readiness: application is ready to serve requests, including required database readiness where appropriate.

Health responses must not include environment variables, connection strings, stack traces or detailed infrastructure secrets.

## 8. Deployment and rollback

1. CI validates the commit.
2. Deploy to a non-production environment where available.
3. Run smoke tests.
4. Deploy production.
5. Verify health, authentication, note ownership, admin authorization, pagination and aggregation scenarios.
6. If checks fail, roll back to the last known-good release and investigate.

## 9. Operational limits

Confirm the current Render plan's sleep behavior, CPU, memory, build, bandwidth and runtime limits before deployment. Record the selected plan and review date.
