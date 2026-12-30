---
description: Execute one build phase of the TTRPG World Builder plan
---

Execute Phase $1 of docs/implementation-plan.md for the TTRPG World Builder.

Before writing code, read in full: docs/architecture.md, docs/data-model.md, the
Phase $1 checklist and the Risks section of docs/implementation-plan.md, and
AGENTS.md (follow its rule to consult the bundled Next.js docs in
node_modules/next/dist/docs/ before writing app code).

Pre-flight: confirm .env exists and DATABASE_URL points at the Neon dev branch.
If not, stop and ask.

Execute only the Phase $1 checklist — adjacent phases are out of scope. Install
dependencies exactly as the version notes in architecture.md §2 require
(Prisma 7, not 8; TypeScript 6, not 7).

Done means: every checklist item complete, `pnpm lint && pnpm build && pnpm test` pass, the
build-status checkboxes in docs/README.md updated, and a report of what you did,
any deviations, and any surprises.
