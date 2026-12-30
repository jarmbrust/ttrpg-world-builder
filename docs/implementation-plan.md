# Implementation Plan

Phased build plan for the **multi-tenant** TTRPG World Builder. Each phase ends in a verifiable,
deployable state. Effort is a rough guide for one experienced developer.

---

## Phase 0 — Scaffold & docs ✅

- [x] `create-next-app` (Next 16.4.4, TS, Tailwind 4, App Router, `src/`, pnpm)
- [x] Pin Node `26.x` (`engines.node` + `.nvmrc`) and `packageManager: pnpm@12.16.1`
- [x] Bump `@types/node` to `^26`; TypeScript `^5` → `^6`
- [x] Lean ESLint 10 config (`@eslint/js`, `typescript-eslint`, `@next/eslint-plugin-next`,
      `@eslint-react`); dropped the EOL/stale plugins
- [x] Rename project to `ttrpg-world-builder`; new GitHub repo; docs rewritten for multi-tenancy

## Phase 1 — Deploy + database *(≈ half day)*

- [x] New **public** GitHub repo `ttrpg-world-builder`; local remote linked
- [ ] Confirm `.gitignore` excludes `.env*`, `node_modules`, `.next`, and local content
- [ ] Create a **Neon** project + branch; capture `DATABASE_URL`
- [ ] Create a **Vercel** project (import repo); configure env vars (see Architecture §7)
- [ ] Configure custom domain `ttrpgworldbuilder.com`
- [x] Disallow AI crawlers (`GPTBot`, `ClaudeBot`, `Google-Extended`, `CCBot`) on everything
      except the public landing/directory (see Architecture §8) — shipped as
      `src/app/robots.ts` (Next metadata route)
- [ ] **Done:** app deploys on Vercel, database reachable

## Phase 2 — Multi-tenant schema + migrations *(≈ 1 day)*

- [ ] Add Prisma 7 (**not 8** — Better Auth's peer range caps at `^7`; see Architecture §2) +
      `@prisma/client`
- [ ] Write schema from [Data Model](data-model.md): `World`, `Membership`, `WorldJoinRequest`,
      world-scoped `Article`/`Tag`/`Image`/`Character`, unified PC/NPC `Character` — domain
      tables only; `User` + `PlatformRole` and all `User` relations are Phase 3 (see the note
      at the top of Data Model §1)
- [ ] Run `prisma migrate dev` against a dev Neon branch
- [ ] Add a `src/lib/db.ts` singleton client
- [ ] **Done:** `prisma studio` shows tables; migrations tracked

## Phase 3 — Auth + platform roles + memberships *(≈ 3.5–4 days)*

- [ ] Install Better Auth + Prisma adapter; generate auth tables; migrate
- [ ] Configure `emailAndPassword`; add `platformRole` + `canCreateWorlds` to `user`
- [ ] Wire `api/auth/[...all]/route.ts`
- [ ] Build the DAL: `verifySession()`, `requireMembership(worldId)`, `authorize(worldId, action)`
      using `unauthorized()` / `forbidden()`
- [ ] Install Vitest + config; add a `pnpm test` script; add the test step to
      `.github/workflows/ci.yml`
- [ ] `authorize()` unit tests written **with** the DAL — anon/player/GM/readOnly/platform-admin
      × read/write edge cases (see D12 + Architecture §10)
- [ ] Security headers in `next.config`: `X-Content-Type-Options`, `Referrer-Policy`,
      `frame-ancestors`, `Permissions-Policy`, HSTS — plus **CSP in report-only mode**
      (collect violations; enforce in Phase 9)
- [ ] Env-var validation at boot: a zod schema over `process.env` that fails fast with a named
      missing variable (full list in Architecture §7)
- [ ] Error tracking: install Sentry (Next.js SDK) with source maps on Vercel — error history
      cannot be backfilled, so it starts here
- [ ] Login + signup pages (closed beta: admin-approval gate)
- [ ] A11y (WCAG 2.2, per D13): 3.3.8 accessible authentication — password fields allow paste,
      password-manager compatible, show/hide toggle; labeled forms with error suggestions
- [ ] Admin onboarding: grant `canCreateWorlds`, create accounts (temp password), first-login change
- [ ] One-time admin seed script `src/scripts/seed-admin.ts` (manual `tsx` run against
      `DATABASE_URL`) — creates the first `ADMIN`; see D11 in the Architecture doc
- [ ] Re-check the a11y lint plugin situation (ESLint 10 compatibility — see D13); install if a
      compatible release now exists
- [ ] Login rate limiting / brute-force protection
- [ ] **Done:** users can log in; per-world memberships resolve; unauthorized access blocked

## Phase 4 — World creation + GM authoring *(≈ 2.5–3 days)*

- [ ] World creation (up to 3 per GM) with slug, name, tagline, quota
- [ ] Article list/create/edit UI under `/w/[slug]/admin` (Markdown editor → DB)
- [ ] Markdown renderer: `react-markdown` + GFM + cross-link resolver (scoped to the world)
- [ ] Unit tests for the markdown cross-link resolver — `[[Slug]]` / `wiki:slug`, world-scoped
      (see D12)
- [ ] Reveal workflow: change `tier`, set `revealedAt`; invalidate `world:<id>` tags
- [ ] Tags + related-article cross-links editing
- [ ] A11y (per D13): labeled editor forms; keyboard-operable tier/reveal controls; tier badges
      are text+icon, never color-only; `aria-live` for save/reveal confirmations
- [ ] Server Actions for all mutations, re-checking `authorize(worldId, …)`
- [ ] Gated pages render dynamically (`dynamic = 'force-dynamic'`) with `Cache-Control: private`
- [ ] **Done:** a GM can create a world, author, link, and reveal articles

## Phase 5 — Player-facing world site *(≈ 3.5 days)*

- [ ] `w/[worldSlug]` shell + navigation (sections from Data Model §2)
- [ ] A11y (per D13): skip-link in the world shell; one `h1` + logical heading order per page;
      per-page titles via the metadata API; `focus-visible` styling across nav and content
- [ ] Section index pages and `/w/[slug]/wiki/[slug]` article page
- [ ] Recaps feed (`/recaps`, newest first) with cross-links
- [ ] Characters: PCs + NPCs, filterable by `kind`; players edit their own PCs
- [ ] `CharacterUpdate` log entries; optional portraits
- [ ] Static map page (`/maps`)
- [ ] `noindex` on gated pages; nothing sensitive in public metadata / OG / `sitemap.xml`
- [ ] **Done:** players browse their world, read, and maintain their own PCs

## Phase 6 — Directory, request-access & GM dashboard *(≈ 3 days)*

- [ ] Landing page + public world directory (taglines)
- [ ] Public-surface metadata groundwork: OG tags, `sitemap.xml`, canonical URLs on the
      landing/directory via the metadata API (nothing sensitive — see Architecture §8)
- [ ] World home for anonymous visitors: tagline + "request access"
- [ ] `WorldJoinRequest` flow (requires an account); GM approves → creates `Membership`
- [ ] GM dashboard: members, pending requests, world settings
- [ ] Playwright setup + E2E suite (see Architecture §10): six happy paths (login, world create,
      author, reveal, player read, join request/approve) + the **cross-world isolation probe**
- [ ] A11y (per D13): semantic tables for members/requests; ≥ 24×24 px targets on compact
      actions (2.5.8); sticky nav must not obscure focused elements (2.4.11)
- [ ] **Done:** a visitor can find a world, request access, and be approved; E2E suite green

## Phase 7 — Images (Cloudinary) *(≈ half day)*

- [ ] Cloudinary signed-upload endpoint + admin upload UI
- [ ] Store `Image.publicId` + `worldId` + `tier`
- [ ] Authenticated delivery route `GET /api/images/[id]` (membership + tier → signed URL)
- [ ] Article covers, character portraits (map art is **deferred** — see
      *Deferred / conditional scope*)
- [ ] **Done:** art is hidden until revealed, served only to authorized world members

## Phase 8 — Quotas & platform admin *(≈ 1 day)*

- [ ] Enforce GM world cap (≤ 3) and per-world `quotaBytes` (sum `octet_length(body)` on write)
- [ ] Platform admin UI: GMs, worlds, quotas, approvals
- [ ] **Done:** admin can manage the platform (world export is deferred — see
      *Deferred / conditional scope*)

## Phase 9 — Polish & hardening *(≈ 1.5–2 days)*

- [ ] Visual polish / theming; landing copy
- [ ] A11y verification (per D13): contrast audit of theme + badges (1.4.3 / 1.4.11 — after
      theming lands), `@axe-core/playwright` scans on main routes, full keyboard-only pass,
      VoiceOver smoke test
- [ ] Security hardening: `robots.txt` + `X-Robots-Tag`, dynamic/private caching audit
      (multi-tenant isolation tests live in Phase 6 — see Architecture §10)
- [ ] Enforce CSP (report-only since Phase 3 — fix remaining violations, then switch to enforce)
- [ ] One-time Neon restore drill (~30 min): verify PITR restore actually works before launch
- [ ] Re-check the a11y lint plugin situation (ESLint 10 compatibility — see D13); install if a
      compatible release now exists
- [ ] Optional later: full-text search (Postgres FTS), clickable map pins, email notifications,
      CI-hosted Playwright, component-level tests, screen-reader matrix beyond VoiceOver

---

## Dependencies

```
Phase 1 → 2 → 3 → 4 → 5 → 6
                       ↘ 7 (after 4)
                           8 → 9
```

## Deferred / conditional scope

Deferred from v1, with an evidence-based re-inclusion rule — **pull both back in only if
Phases 2–6 are complete and verified by Jan 5 2027**; otherwise they are the first post-MVP
work:

- **Map art** (Phase 7 — article covers and character portraits stay in scope)
- **World export** — zip of Markdown files (Phase 8)

Testing layers also deferred (see D12 + Architecture §10): component-level tests, a separate
integration tier, CI-hosted Playwright, and the a11y lint plugin (blocked on ESLint 10
compatibility — see D13).

## Risks / watch-outs

- **Multi-tenant isolation** is the biggest risk — every query must filter by `worldId`. Centralize
  it in the DAL and test cross-world access explicitly.
- **Better Auth + Prisma adapter** version alignment — follow Better Auth's current docs at
  implementation time (it moved fast after the Vercel acquisition).
- **`unauthorized()` is experimental** (`experimental.authInterrupts`) — fall back to
  `redirect('/login')` / manual 401 if needed.
- **Prisma 8 is stable but blocked for us** — Better Auth's adapter peer range is
  `^5 || ^6 || ^7`; stay on Prisma **7.x** until Better Auth widens it (re-check at Phase 3).
  **TypeScript 7 is still blocked** — `typescript-eslint`'s peer range is `typescript <6.1.0`,
  and its experimental `tsgo` backend is not production-ready. ESLint 10 is in use via the lean
  config; if you later want import or accessibility rules, add `eslint-plugin-import-x` or a
  maintained a11y plugin.
