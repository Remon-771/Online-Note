# Decisions the owner must confirm (recommended default first)

| # | Decision | Recommended default | Why |
|---|---|---|---|
| D1 | Backend | Node 20 LTS + Express 4/5, JavaScript or TypeScript (TS recommended) | Matches Mongoose, simple to review |
| D2 | Frontend | React + Vite, hand-written CSS (or Tailwind utilities), NO UI template/kit | Task says "do not use any templates" |
| D3 | Pagination | Offset (`page`/`limit`) | Simple; assignment only needs pagination |
| D4 | Token design | Access token only, Bearer header, 15-30 min | Fewer moving parts; no extra index |
| D5 | Interests view access | Admin only (superseded by approved user-visible names-only groups view below) | Exposes other users' data |
| D6 | Public posts | Public posts (superseded by approved private group posts below) | Original assignment behavior |
| D7 | Delete user | Cascade delete notes + posts | Avoids orphans |
| D8 | Redis | No | Not required; single instance |
| D9 | UI effort vs task rule | Clean, polished but small UI (see FRONTEND_UI_SPEC) | Task says frontend is NOT a priority and not to waste time on it; evaluators score backend |

IMPORTANT CONFLICT TO RESOLVE (D9): the assignment says the visual style is not a priority, but the owner wants an attractive UI. Resolution: build the UI AFTER backend acceptance tests pass, keep it to the pages listed, no animation libraries, no templates.

## Approved owner decisions (2026-12-03)

| Decision | Approved behavior |
|---|---|
| Public-post conflict | Replace the original public-post visibility rule with private interest-group posts. The original assignment remains preserved, with this explicit override recorded in `docs/03-requirements/ASSIGNMENT_CONSTRAINTS.md`. |
| Group lifecycle | Admin creates unique interest groups; authenticated Users and Admins may join/leave existing groups through their profile interests. |
| Post assignment | Each new post belongs to exactly one group the author has joined. |
| Read access | Group members may read group posts; Admin may read every group as a moderation bypass. Publishing still requires membership. |
| Existing posts | Posts without a group remain stored but are excluded from group feeds and treated as archived/unassigned. |
| Aggregation | Keep the one `User.aggregate()` + `$lookup` author-post query; require authentication and filter results to the viewer's memberships, except Admin. |
| Member feed UX | Add a paginated combined feed sourced only from the signed-in user's memberships. Admin's group-page read bypass does not widen this personalized feed. Reuse the existing posts interest/date index. |
| Interest groups UI | Remove popularity cards. Show joined groups as cards with View posts/Leave; keep all catalog groups in a paginated directory with Join actions. Add a shared Publish Post composer with a membership-only group selector. |
