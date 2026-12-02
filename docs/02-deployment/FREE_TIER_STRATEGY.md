# Free-Tier-First Hosting Strategy

## 1. Approved providers

| Layer | Provider | Initial purpose |
|---|---|---|
| Frontend | Vercel | Frontend build and hosting |
| Backend | Render | Node.js REST API |
| Database | MongoDB Atlas | Managed MongoDB |
| Source control | GitHub | Repository and CI workflow |

Use free tiers where currently available and permitted. Provider plan names, quotas, commercial-use terms and prices change; verify them immediately before deployment.

## 2. Operating assumptions

- Free hosting is a cost-control choice, not a production availability guarantee.
- A sleeping backend can make the first request slow.
- Free plans may restrict compute, memory, build minutes, bandwidth, database storage, connections, backups or custom domains.
- A free database may not provide the recovery guarantees expected for important production data.
- Do not use this free-first arrangement for sensitive or business-critical production data without reviewing provider terms, security controls, backup capabilities and applicable privacy obligations.

## 3. Free-tier design rules

1. Keep the backend stateless.
2. Persist application data only in MongoDB Atlas, not on the Render filesystem.
3. Avoid unnecessary always-on services.
4. Do not add Redis unless a demonstrated requirement justifies its cost and operational complexity.
5. Use bounded queries and pagination.
6. Limit request body size and expensive operations.
7. Avoid unbounded aggregation results.
8. Use a connection pool sized for the chosen database tier.
9. Keep logs useful but avoid excessive high-volume debug logging in production.
10. Monitor quotas and resource use.

## 4. Upgrade triggers

Review an upgrade when one or more of these occur:
- Cold-start delay is unacceptable for the intended user experience.
- Service sleeps or quota restrictions disrupt required usage.
- CPU, memory, connection or bandwidth limits are regularly approached.
- Database storage or connection limits are approached.
- Required backups, point-in-time recovery or stronger availability are unavailable on the free plan.
- Measured p95/p99 latency or error rate misses the approved SLO under representative load.
- The application becomes commercial or its usage no longer fits the provider's free-plan terms.

Upgrade based on observed metrics and risk, not guessed user counts alone.

## 5. Cost controls

- Set provider usage alerts where available.
- Review usage at least monthly.
- Avoid deploying duplicate production services.
- Keep development and production resources clearly named.
- Record the selected plan, quotas, region and review date in the deployment record.
- Do not assume a platform's free tier will remain unchanged.
