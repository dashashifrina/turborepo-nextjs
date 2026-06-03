# Repo guidance

## Codebase Map

See `.obvious/codebase-map.md`.

## Rules

<!-- synthesized from: .github/copilot-instructions.md, README.md (files found in SCAN) -->

- **No barrel files** — import directly from the source file. Never create `index.ts` aggregators in `modules/`. Prevents bundle bloat and RSC boundary confusion.
- **Server-first rendering** — default to Server Components; add `'use client'` only for interactivity (forms, animations, browser APIs). Do NOT promote a whole page to client for a single button.
- **Module structure** — per-module: `ui/` (presentational), `server/` (server functions), `lib/` (utilities), `hooks/` (client hooks), `types.ts`, `constants.ts`. Pages import only what they need directly.
- **Env vars** — always import from `@/env` (validated zod schema in `apps/web/env.mjs`), never `process.env` directly. New vars require update to both `env.mjs` AND `turbo.json build.env`.
- **Auth** — Clerk. Server-side: `auth()` from `@clerk/nextjs/server`. Middleware in `apps/web/middleware.ts` is the single auth boundary — do not add per-route guards. tRPC procedures use `protectedProcedure` for authenticated endpoints.
- **API layer** — tRPC (type-safe). Routers in `modules/*/server/procedures.ts`. Client usage requires `'use client'` + `useTRPC()`. Always use `superjson` transformer. Throw `TRPCError` with appropriate codes.
- **Database** — Prisma + NeonDB PostgreSQL. Run `pnpm prisma generate` after schema changes, `pnpm prisma db push` to sync, `pnpm prisma migrate dev` for migrations.
- **Styling** — Tailwind CSS 4 + design-system. Import components from `@workspace/design-system/components/ui/<name>`. Use `cn()` from `@workspace/design-system/lib/utils`. Run `pnpm format` to auto-sort Tailwind classes.
- **Commits** — conventional commits (feat/fix/refactor/docs/test). Significant architecture decisions require an ADR in `docs/adr/`.
- **Pre-PR checklist** — `pnpm typecheck && pnpm lint` must be clean.

## Local Verification

> **Warning:** Running full-repo typecheck, lint, or tests may OOM or timeout in the sandbox for large repos.
> Use the scoped commands below when verifying changes.

### Verified Commands

```bash
# Install dependencies
pnpm install

# Typecheck (apps/web)
cd apps/web && pnpm typecheck  # verified: exits 0

# Lint (full repo with Biome)
pnpm lint                       # verified: runs (4 pre-existing warnings, not errors)

# Start dev server
cd apps/web && pnpm dev         # verified: starts on port 3000 in 1439ms
```

### Scoped Workflow

Run these commands to verify changed files without triggering a full-repo scan:

1. **Typecheck changed files:** `cd apps/web && tsc --noEmit --emitDeclarationOnly false`
2. **Lint changed files:** `pnpm exec biome check <path/to/changed/file>`

<!-- local-verification-summary:v1 -->
- **Typecheck command:** `cd apps/web && pnpm typecheck` | verified
- **Lint command:** `pnpm lint` | verified
- **Test command:** not_discovered
- **Scoped typecheck:** `cd apps/web && tsc --noEmit --emitDeclarationOnly false` | verified
- **Scoped lint:** `pnpm exec biome check <file>` | verified
- **Scoped test:** not_supported
- **Full-repo check safe:** yes
- **Scoped alternatives discovered:** yes
<!-- /local-verification-summary -->

## Sandbox Snapshot

- **Snapshot ID:** `x6uexwlt3mxr2jhlsyot:default`
- **Captured:** `2026-06-03T17:04:07.929Z`
- **Dev stack healthy:** yes

## Bibliography

Nodes upserted during autobuild-setup scan:
- `turborepo-nextjs-starter` (system) — repo root
- `turborepo-nextjs-web` (system) — apps/web
- `turborepo-nextjs-design-system` (system) — packages/design-system
- `turborepo-nextjs-storybook` (system) — apps/storybook
- `turborepo-nextjs-clerk-auth` (integration) — apps/web/middleware.ts
- `turborepo-nextjs-prisma-neondb` (infrastructure) — apps/web/prisma
- `turborepo-nextjs-inngest` (integration) — apps/web/inngest

7 nodes created, 0 reused.

## Security Scan

> **Note:** security_scan_not_triggered — repository dashashifrina/turborepo-nextjs is not yet registered in Obvious workspace (Settings → Repositories). Trigger manually using the trigger_security_onboarding tool once the repo is connected.

## Runbooks

[Populated by autobuild-runbooks skill when requested. See `.obvious/runbooks/` after that skill runs.]
