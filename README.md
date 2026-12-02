# Folio — Secure Note-Taking App
React (Vite) + Express + MongoDB/Mongoose + JWT + Argon2id. Specs live in `docs/` and `CLAUDE.md`.

## Run locally
```bash
npm run setup
cp backend/.env.example backend/.env
npm run dev
```
Set `MONGODB_URI` in `backend/.env` to use Atlas. If it is empty or unreachable in development, Folio starts a local MongoDB (data in `backend/.data`; first run downloads the binary).

**Login:** the first admin is created automatically: `admin@folio.dev` / `Admin@12345678` (change via `ADMIN_EMAIL`/`ADMIN_PASSWORD`). Set `SEED_DEMO=true` for 50 demo users (password `Passw0rd!Demo`). The first `npm test` run may download a MongoDB binary; tests use an isolated database and never touch configured Atlas data.

## Interest groups and posts
Admins create interest groups. Users and Admins join/leave groups from the Interest groups page. Joined groups appear as cards with View posts/Leave actions; all groups remain available in the paginated directory. The Post feed shows newest posts only from the signed-in user's joined groups, and the Publish Post composer lets the user choose one of those groups. New posts are visible only to that group's members; Admin may read every group page. Existing posts without a group stay archived/unassigned. This owner-approved rule supersedes the original public-post requirement.

## Indexes (8 custom indexes, all via `schema.index()`)
users: `{email:1}` unique · `{createdAt:-1,_id:-1}` · `{interests:1}` — notes: `{owner:1,createdAt:-1,_id:-1}` · `{createdAt:-1,_id:-1}` — posts: `{author:1,createdAt:-1,_id:-1}` · `{interest:1,createdAt:-1,_id:-1}` — interests: `{name:1}` unique.

## Aggregations
`users.service.js#groupByInterests` uses one `User.aggregate()` for popularity grouping. `posts.service.js#postsOfUser` uses one authenticated `User.aggregate()` with `$lookup`, filtered to shared groups except for Admin.

Note filters (pin/favorite/category/tags/search) use the existing owner/date indexes; no speculative indexes are added.

## Deploy
Atlas → Render (root `backend`, `npm start`, environment variables from `.env.example`, `FRONTEND_ORIGINS` = Vercel URL) → Vercel (root `frontend`, `VITE_API_BASE_URL` = Render URL + `/api/v1`). See `docs/02-deployment`.
