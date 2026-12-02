# CI/CD and Release Workflow

## 1. Source control

- GitHub is the source of truth.
- Protect the production branch.
- Require review for changes to authentication, authorization, schemas, indexes, aggregation pipelines and deployment configuration.
- Never commit `.env`, credentials, database dumps containing personal data or production tokens.

## 2. Pull request checks

Run appropriate checks before merge:
1. Dependency installation from lockfile.
2. Formatting and lint checks.
3. Static/type checks where applicable.
4. Unit tests.
5. Integration tests against an isolated test database.
6. API and authorization tests.
7. Build verification.
8. Dependency vulnerability scan.
9. Secret scanning where available.

## 3. Deployment separation

- Vercel builds and deploys the frontend.
- Render builds and deploys the backend.
- Preview deployments use non-production configuration.
- Production secrets are not exposed to untrusted pull-request builds.
- Production database access is restricted to the production backend.

## 4. Release checklist

- [ ] Requirements and acceptance criteria are met.
- [ ] CI checks pass.
- [ ] Database schema and index changes are reviewed.
- [ ] Required aggregation scenarios pass.
- [ ] User/admin authorization tests pass.
- [ ] Environment variables are configured.
- [ ] CORS production origin is exact.
- [ ] Atlas network and database permissions are verified.
- [ ] Health checks pass.
- [ ] Smoke tests pass.
- [ ] Rollback version is known.

## 5. Rollback

- Keep a known-good frontend and backend release reference.
- Roll back application deployments when a release fails.
- Treat database schema changes separately: prefer backward-compatible changes and document forward/backward compatibility.
- Do not assume rolling back application code automatically rolls back database data or indexes.
