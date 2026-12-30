<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Project rails — TTRPG World Builder

- **Read the docs before coding:** `docs/architecture.md`, `docs/data-model.md`, and the
  current phase in `docs/implementation-plan.md`. The docs are the spec and are kept
  current; if code and docs disagree, stop and ask.
- **One phase per task.** Execute only the assigned phase's checklist.
- **Versions are deliberate** (architecture.md §2): `next`/`react`/`react-dom` are
  exact-pinned; Prisma stays on 7.x; TypeScript stays on 6.x. Never bump a major or
  change a pin without asking.
- **Multi-tenant invariant:** every query is scoped by `worldId` through the DAL
  (architecture.md §4). Prisma is server-only and never imported from client components.
- **Accessibility:** WCAG 2.2 AA is the target (architecture.md D13). Never signal status by
  color alone; label every form; keep everything keyboard-operable with visible focus.
- **Done means:** the phase checklist is complete, `pnpm lint && pnpm build && pnpm test` pass,
  and the build-status checkboxes in `docs/README.md` are updated.
- **Propose, don't decide.** If the docs don't cover it, ask.
