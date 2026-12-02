# Access Matrix

OWN = only records they own. MEMBER = group member. ALL = any record. "—" = forbidden. PUBLIC = no login needed.

| Resource / action | Anonymous | User | Admin |
|---|---|---|---|
| Register / login | yes | yes | yes |
| Own profile read/update | — | OWN | OWN |
| Notes: create, list, read, update, delete | — | OWN | OWN |
| Notes: list/read everyone's | — | — | ALL (read only) |
| Notes: edit/delete others' | — | — | — (task says "view" only) |
| Users: list / create / update / delete | — | — | ALL |
| Interest catalog: list | — | ALL | ALL |
| Interest groups: create | — | — | ALL |
| Interest membership: join / leave | — | OWN | OWN |
| Posts: create in group | — | MEMBER | MEMBER |
| Group feed: read | — | MEMBER | ALL (approved read bypass) |
| Post feed: read joined groups | — | MEMBER (own memberships) | MEMBER (own memberships; no feed bypass) |
| Posts: delete | — | OWN | ALL |
| Posts of a user: view | — | MEMBER (shared groups only) | ALL (grouped posts only) |
| Users grouped by interests | — | ALL (names only) | ALL (names only) |

## Rules
1. Role is read from the DATABASE user on every request (token carries only `sub`), so demotion/deletion applies immediately.
2. Ownership is enforced inside the query: `{ _id, owner: req.user.id }`. "Not found" and "not yours" both return 404.
3. `role`, `owner`, `author` are never accepted from the body, except Admin creating/updating a user.
4. Every admin action writes an audit log line (actor id, action, target id; no secrets).
5. Group membership and role are loaded from the database on each authenticated request. A post write must target one of the author's memberships; the client cannot grant itself access by changing request data.
6. Posts with no group (legacy/unassigned) are excluded from all user-facing post feeds, including Admin views.
