# AI Implementation Plan and Kickoff Prompt

## Reading order for the AI
1. Assignment PDF (authoritative) 2. CLAUDE.md 3. docs/00-product/SRS.md 4. docs/03-requirements/* 5. docs/04-design/* 6. docs/05-quality/* 7. docs/01-architecture and docs/02-deployment.
If two files disagree, STOP and ask; the assignment wins.

## Gates (AI must ask approval at each)
- Gate 1: owner answers DECISIONS.md -> AI posts a requirements-to-design map.
- Gate 2: backend scaffold + models + the 6 indexes + seed script -> owner reviews indexes.
- Gate 3: auth + RBAC + notes + users + posts + both aggregations with tests passing.
- Gate 4: security hardening + OpenAPI + load test report.
- Gate 5: frontend per FRONTEND_UI_SPEC.
- Gate 6: deployment (Atlas -> Render -> Vercel) + smoke test.

## Kickoff prompt (paste with the docs zip and the PDF)
"Read the assignment PDF and every file in this repo's docs folder and CLAUDE.md. Do not write code yet. Produce: (1) a requirements-to-design map, (2) a list of any conflicts or missing details, (3) your recommended answers to DECISIONS.md. Wait for my approval before each gate in AI_IMPLEMENTATION_PLAN.md. Never add an index that is not in DATABASE_DESIGN_AND_INDEXES.md."
