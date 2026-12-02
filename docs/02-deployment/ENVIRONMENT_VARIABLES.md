# Environment Variables Contract

This document defines variable names and handling rules. It contains no real secrets.

## 1. Backend — Render

| Variable | Required | Purpose | Secret? |
|---|---:|---|---:|
| `NODE_ENV` | Yes | Runtime environment | No |
| `PORT` | Platform-dependent | HTTP listener port | No |
| `MONGODB_URI` | Yes | Atlas connection string | Yes |
| `JWT_ACCESS_SECRET` | If symmetric JWT signing is selected | Access-token signing secret | Yes |
| `JWT_ACCESS_TTL` | Yes | Access-token lifetime | No |
| `JWT_ISSUER` | Recommended | Expected JWT issuer | No |
| `JWT_AUDIENCE` | Recommended | Expected JWT audience | No |
| `FRONTEND_ORIGINS` | Yes | Comma-separated exact allowed origins | No |
| `LOG_LEVEL` | Recommended | Logging verbosity | No |

Additional refresh-token, cookie, email or password-reset variables must be added only if those features are approved in the SRS and authentication design.

## 2. Frontend — Vercel

| Variable | Purpose | Secret? |
|---|---|---:|
| Framework-specific public API base URL | Render API URL | No |

For Next.js, a public variable may use `NEXT_PUBLIC_API_BASE_URL`. Public variables are bundled for client access and must never contain secrets.

## 3. Local development

- Use an ignored `.env` file.
- Commit `.env.example` with placeholder values only.
- Validate required variables at application startup.
- Never print secret values in logs or error messages.
- Never pass backend secrets into frontend build environments.

## 4. Secret rotation

Document who can rotate each secret, how the old credential is invalidated, and how deployments are updated. JWT signing-key rotation must account for token verification and expiration.
