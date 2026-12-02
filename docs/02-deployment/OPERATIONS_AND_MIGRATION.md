# Operations, Recovery and Cloud Migration

## 1. Minimum monitoring

Track:
- Request count and throughput.
- p50, p95 and p99 response latency.
- HTTP 4xx and 5xx rates.
- Process memory and CPU where exposed by the host.
- Backend restarts and cold-start effects.
- MongoDB connection failures and pool saturation.
- Slow query observations and examined-versus-returned documents.
- Rate-limit rejections.
- Authentication and authorization failures.
- Deployment and health-check failures.

Do not log passwords, JWTs, authorization headers, database URIs, private note bodies or unnecessary personal data.

## 2. Alerts and incident response

Define thresholds after baseline measurements. At minimum, investigate:
- Sustained elevated 5xx rate.
- Readiness or database connectivity failures.
- Unexpected process restarts.
- Database storage or connection limits approaching.
- Abnormal login failures or rate-limit activity.
- Backup failure or inability to restore.

Maintain an incident record with time, impact, symptoms, mitigation, root cause and follow-up actions.

## 3. Backup and recovery

- Verify Atlas backup capabilities on the selected plan.
- Define RPO and RTO with the project owner.
- Test restoration into an isolated environment.
- Restrict backup access.
- Avoid storing unencrypted database exports in the repository.
- Document recovery of application configuration and secrets separately.

## 4. Upgrade path

### Backend
Move from a sleeping/free Render service to a paid always-on Render service or another compatible Node.js host. Keep deployment-specific behavior outside business logic.

### Database
Move from a free Atlas cluster to a paid cluster when storage, throughput, connection, backup, availability or operational requirements demand it. Validate compatibility and plan migration/backup before changing tiers.

### Frontend
Remain on Vercel or move to another static/frontend host if plan terms, commercial use, cost or requirements change.

### Optional cache
Introduce managed Redis only after a measured need. Ensure the application still behaves correctly if the cache is unavailable, unless a specific feature explicitly requires it.

## 5. Migration principles

- Keep configuration externalized.
- Keep data access behind repositories/services.
- Avoid provider-specific business logic.
- Use documented deployment scripts and environment contracts.
- Test migration in staging.
- Take and verify a restorable backup before database migration.
- Plan DNS, TLS, CORS, secrets, monitoring and rollback.
- Do not promise zero downtime unless the migration design and service plan support it.
