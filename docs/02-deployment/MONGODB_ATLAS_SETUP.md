# MongoDB Atlas Setup and Security Specification

## 1. Database responsibility

MongoDB Atlas is the persistent system of record. The application must use MongoDB through Mongoose.

Required collections:
- `users`
- `notes`
- `posts`

Additional session/refresh-token storage may be considered only after the token lifecycle is approved.

## 2. Environments

Prefer separate Atlas projects or clusters for development and production when practical. At minimum:
- Separate database names and credentials.
- No production data in local development or preview environments unless explicitly authorized and appropriately protected.
- No production write access from preview deployments.

## 3. Database user

- Create an application-specific database user.
- Grant only the roles needed for the application's database.
- Do not use an Atlas administrative account in the application.
- Rotate credentials if exposed.
- Store credentials only in Render server-side environment variables.

## 4. Network access

- Restrict Atlas network access to known application egress addresses where the hosting plan and deployment setup allow it.
- If the selected Render plan does not provide stable outbound IPs, evaluate the available secure networking options before deployment.
- Do not treat `0.0.0.0/0` as a default secure configuration. If temporarily used for a constrained development setup, document the risk, use strong credentials and TLS, and remove it when a narrower option is available.
- Verify TLS is used for database connections.

## 5. Mongoose connection management

- Use one managed connection lifecycle per application process.
- Configure pool limits based on the Atlas tier and expected application instances.
- Set server-selection and socket timeouts deliberately.
- Handle connection failure and recovery.
- Do not log the full connection URI.
- Ensure the application does not report readiness while its required database dependency is unavailable.

## 6. Schema, indexes and query requirements

- Define schemas and validators before endpoint implementation.
- Declare indexes with Mongoose `schema.index()`.
- Each index must be justified by a required list, read or aggregation query.
- Avoid redundant and speculative indexes.
- Review index key order for compound query patterns.
- Measure query plans using `explain("executionStats")`.
- Paginate all list operations.
- Preserve the assignment's exact one-call aggregation constraints.

## 7. Backup and recovery

Before using the database for valuable or production data:
- Verify which backup and restore features are available on the selected Atlas plan.
- Define backup frequency, retention, recovery point objective (RPO) and recovery time objective (RTO).
- Test restoration, not just backup creation.
- Export or retain migration/seed procedures separately from backups.
- Do not claim a recovery guarantee that the selected plan does not provide.

## 8. Free-tier limits

Record current storage, connection, throughput, backup, region and feature limitations at setup time. Reassess when usage grows. Do not design the application around an assumed unlimited database.
