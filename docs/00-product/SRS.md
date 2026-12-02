# SRS — Secure Note-Taking Application

Status: Existing project requirements plus the owner-approved interest-group post change (2026-12-03); other open decisions remain listed in `docs/04-design/DECISIONS.md`.

## 1. Scope
REST API + functional web frontend. Roles: User, Admin. Collections: users, notes, posts, interests.

## 2. Functional requirements (IDs are used in tests)
| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-AUTH-1 | Register (role always `user`) | 201; password stored only as hash; duplicate email -> 409; any `role` in body is ignored |
| FR-AUTH-2 | Login | 200 + access token; wrong email and wrong password return the SAME 401 message |
| FR-AUTH-3 | Get/update own profile (name, interests) | `GET/PATCH /me`; cannot change own role |
| FR-NOTE-1 | User creates note | owner = token user, never from body |
| FR-NOTE-2 | User lists own notes (paginated) | only own notes; deterministic sort |
| FR-NOTE-3 | User reads/updates/deletes own note | another user's note -> 404 (not 403) |
| FR-ADM-1 | Admin lists all users (paginated) | password hash never returned |
| FR-ADM-2 | Admin creates / updates / deletes user | cannot delete or demote the last admin; deleting a user also deletes that user's notes and posts |
| FR-ADM-3 | Admin lists everyone's notes (paginated, optional `ownerId` filter) | read-only on others' notes |
| FR-ADM-4 | Admin inherits all User note capabilities on own notes | |
| FR-INT-1 | Users grouped by interests | exactly one `aggregate()` call; paginated groups |
| FR-POST-1 | Authenticated member creates/deletes own posts in a joined group | author from token; group selected from existing memberships |
| FR-POST-2 | Authenticated member views a user's posts only for groups they share; Admin may view all grouped posts | single aggregation with `$lookup`; paginated; unassigned legacy posts excluded |
| FR-POST-3 | Member feed lists posts from the viewer's joined groups | server-derived memberships; paginated; newest first; no client-supplied group filter |
| FR-GROUP-1 | Admin creates interest groups | unique normalized name; duplicate -> 409 |
| FR-GROUP-2 | Users and Admin join/leave existing groups via profile interests | unknown group names rejected; memberships are loaded from the database |
| FR-GROUP-3 | Group feed visibility | members only; Admin may read all groups through the group page; no public group-post endpoint |

## 3. Non-functional requirements
| ID | Requirement |
|---|---|
| NFR-SEC | Every control in SECURITY_DESIGN.md passes its test |
| NFR-PERF | Every list/read query uses an index (`explain("executionStats")` shows IXSCAN, no COLLSCAN) |
| NFR-TRAFFIC | Targets come from a stated load test (TESTING_AND_ACCEPTANCE.md); no fixed RPS is promised |
| NFR-UX | Frontend meets FRONTEND_UI_SPEC.md |
| NFR-OPS | Health endpoints, structured logs, graceful shutdown |

## 4. Out of scope (do not add without approval)
Email verification, password reset, OAuth, file uploads, Redis, microservices, an anonymous/global public posts feed, note sharing, search.

The original assignment required posts to be public. The owner explicitly approved replacing that requirement with FR-GROUP-1 through FR-GROUP-3 on 2026-12-03; see `docs/03-requirements/ASSIGNMENT_CONSTRAINTS.md`.

## 5. Open decisions
See 04-design/DECISIONS.md. Do not code until the owner answers them.
