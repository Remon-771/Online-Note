# Vercel Frontend Deployment Specification

## 1. Responsibility

Vercel hosts the frontend only. The frontend communicates with the Render REST API over HTTPS.

## 2. Repository configuration

- Connect the approved GitHub repository.
- Set the frontend project root directory if the repository is a monorepo.
- Configure the correct build command and output settings for the selected frontend framework.
- Use the package manager and lockfile committed to the repository.
- Configure preview deployments separately from production.

## 3. Environment variables

Only public frontend configuration belongs in the frontend environment, for example:

- `NEXT_PUBLIC_API_BASE_URL` for a Next.js application, or the framework-equivalent public variable.

Never add:
- `MONGODB_URI`
- JWT signing secrets
- database passwords
- private API keys
- refresh-token signing secrets

Public-prefixed frontend variables are exposed to browser code; treat them as public.

## 4. Security configuration

- Enforce HTTPS.
- Configure the backend CORS allowlist with the exact production frontend origin.
- Do not use wildcard CORS with credentials.
- Do not put secrets in frontend source, build output or client-side environment variables.
- Avoid storing long-lived sensitive tokens in localStorage. Final token transport must be selected in the authentication design.
- Apply appropriate security headers, either at the hosting layer or application layer, without conflicting duplicate policies.

## 5. Deployment workflow

1. Pull request opens a preview deployment.
2. CI runs lint, type checks (if applicable), tests and build.
3. Review the preview against acceptance criteria.
4. Merge to the protected production branch.
5. Vercel deploys production.
6. Verify the frontend can reach the production Render API.
7. Verify browser console and network logs contain no secrets or sensitive response data.

## 6. Rollback

Use the provider's deployment rollback capability where available. After rollback, verify the frontend API base URL and compatibility with the currently deployed backend API.

## 7. Operational notes

- Preview environments must not receive production database credentials.
- Confirm current Vercel plan restrictions and commercial-use terms before use.
- Keep frontend and backend release compatibility documented.
