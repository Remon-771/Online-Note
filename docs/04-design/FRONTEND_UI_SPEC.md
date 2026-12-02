# Frontend / UI Specification

Goal: attractive, simple, user-friendly. Build only after the backend passes its tests. No templates, no UI kits.

## Pages
1. **Login / Register** (tabs or two routes), inline field errors, password show/hide, loading state on submit.
2. **Notes** (user home): list with search-free pagination, "New note" button -> modal or page, edit/delete with confirm dialog, empty state ("No notes yet").
3. **Profile**: name and current interest-group membership chips; manage memberships through the Interest groups page.
4. **Post feed**: `/feed` lists newest posts from the signed-in user's joined groups, with pagination. A prominent Publish Post action opens a composer whose group selector contains only the user's memberships.
5. **User posts**: `/u/:id` shows paginated posts only from groups shared with the viewer; own posts can be deleted here.
6. **Admin area** (visible only if role is admin; guarded in UI AND server): Users table (pagination, create, edit role/name, delete with confirm) and All notes (filter by owner). Admins also get group creation on the shared Interest groups page.
7. **Interest groups** (authenticated User and Admin): joined groups appear as cards with View posts and Leave actions. All catalog groups appear in a paginated directory with Join actions for non-members; no popularity section. Group feed pages allow members to read posts and link to the shared Publish Post composer; Admin can read all group pages.

## UX rules
- States for every screen: loading (skeletons), empty, error with retry, success toast.
- Cold-start friendly: if the first API call takes > 3 s show "Waking up the server…" and retry GET requests up to 2 times; never auto-retry POST/PATCH/DELETE.
- Forms: validation on blur and submit, disabled submit while pending, keyboard accessible, labels linked to inputs.
- Accessibility: contrast >= 4.5:1, focus rings, aria-labels on icon buttons, semantic HTML.
- Responsive: works at 360 px width and desktop; table scrolls horizontally on mobile.
- Auto logout and redirect to login on 401; 403 shows a "Not allowed" page.
- Never render group posts unless the API authorizes the user's membership (Admin read bypass is enforced server-side).

## Visual style
- Design tokens in one CSS file: 1 primary color, neutral grays, 8 px spacing scale, radius 10-12 px, soft shadows, system font stack or one Google font.
- Light theme required; dark theme optional via `prefers-color-scheme`.
- Layout: top bar (logo, nav, user menu), centered content max-width 960 px, cards for notes.

## Frontend security
No secrets in env; `VITE_API_BASE_URL` only; token in memory; escape all user content.
