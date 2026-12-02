# REST API Specification (base path `/api/v1`)

Success responses use `{ "data": ..., "meta": { "page", "limit", "total", "totalPages" } }` for list routes. Errors use `{ "error": { "code", "message", "details", "requestId" } }`. Lists accept `page=1&limit=20`, max limit 50. Inputs are validated and unknown fields rejected.

| Method & path | Auth | Role/access | Purpose |
|---|---|---|---|
| POST /auth/register | no | — | Register user; role forced to user |
| POST /auth/login | no | — | Login and return access token |
| GET /me | yes | any | Read own profile |
| PATCH /me | yes | any | Update name and join/leave known interest groups |
| GET /notes | yes | any | Paginated list of own notes |
| POST /notes | yes | any | Create own note |
| GET /notes/:id | yes | any | Read own note; other-owner -> 404 |
| PATCH /notes/:id | yes | any | Update own note |
| DELETE /notes/:id | yes | any | Delete own note |
| GET /admin/notes | yes | admin | Paginated list of all notes, optional `ownerId` |
| GET /admin/users | yes | admin | Paginated user list |
| POST /admin/users | yes | admin | Create user |
| GET /admin/users/:id | yes | admin | Read user |
| PATCH /admin/users/:id | yes | admin | Update user, role and memberships |
| DELETE /admin/users/:id | yes | admin | Delete user and cascade data |
| GET /interests | yes | any | Paginated interest-group catalog |
| GET /users/by-interests | yes | any | Aggregation 1; paginated groups sorted by popularity; names only |
| POST /admin/interests | yes | admin | Create a unique group |
| GET /interests/:interest/posts | yes | member; admin bypass | Paginated group feed; non-members -> 403 |
| GET /posts/feed | yes | any authenticated member | Paginated posts from the viewer's server-loaded group memberships |
| POST /posts | yes | group member | Create own post in one joined group |
| DELETE /posts/:id | yes | author or admin | Delete post |
| GET /users/:id/posts | yes | any authenticated member; admin bypass | Aggregation 2 with `$lookup`; only shared groups |
| GET /health/live, /health/ready | no | — | Liveness and database readiness |

### Group and post behavior
- Admin creates groups. Users and Admins join/leave existing groups through profile interests.
- New posts belong to exactly one group the author has joined.
- Members can read that group's posts. Admin can read all groups, but must join a group to post there.
- The combined Post feed includes only posts from the authenticated viewer's own memberships, including for Admin; group memberships are never accepted from the client.
- Legacy posts without a group remain stored but are excluded from feeds and user-post aggregation.
- The owner approved this private-group behavior as an explicit override to the original assignment's public-post requirement; see `docs/03-requirements/ASSIGNMENT_CONSTRAINTS.md`.

Status codes: 200, 201, 204, 400 (validation), 401 (missing/invalid token), 403 (role/membership), 404 (missing resource or not owner), 409 (duplicate email/group), 429 (rate limit), 500 (generic error).
