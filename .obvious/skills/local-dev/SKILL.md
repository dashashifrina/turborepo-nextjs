---
name: local-dev
version: 1.0.0
description: Bring the turborepo-nextjs local development environment up from scratch.
category: local-dev
triggers:
  - local dev setup
  - run repo locally
  - start dev server
  - bring up local stack
author: autobuild-setup
created: 2026-06-03
---

## Prerequisites

- **Node.js** v22.x — required (repo uses v22.17.1 per .nvmrc; install via `n 22` if v20 is active)
- **pnpm** v10.14.0 — install via `npm install -g pnpm@10.14.0`
- No Docker required — external services (NeonDB, Clerk) are cloud-hosted

## Install

```bash
# Install Node.js v22 if needed (system had v20)
npm install -g n && n 22
hash -r

# Install pnpm
npm install -g pnpm@10.14.0

# Install all workspace dependencies (also runs prisma generate via postinstall)
pnpm install
```

## Environment

Copy and populate the env file for the web app:

```bash
cp apps/web/.env.example apps/web/.env.local
```

Required env vars (all must be real values for full functionality):

| Variable | Source | Required |
|---|---|---|
| `DATABASE_URL` | NeonDB project → Connection String | Required |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk Dashboard → API Keys | Required |
| `CLERK_SECRET_KEY` | Clerk Dashboard → API Keys | Required |
| `GITHUB_ID` | GitHub OAuth App → App ID | Required |
| `GITHUB_SECRET` | GitHub OAuth App → Client Secret | Required |
| `GITHUB_ACCESS_TOKEN` | GitHub PAT (personal access token) | Required |
| `OPENAI_API_KEY` | OpenAI Platform → API Keys | Required |
| `E2B_API_KEY` | E2B Dashboard → API Keys | Required |
| `INNGEST_SIGNING_KEY` | Inngest Dashboard → Environment keys | Required |
| `INNGEST_EVENT_KEY` | Inngest Dashboard → Environment keys | Required |
| `NEXT_PUBLIC_APP_URL` | `http://localhost:3000` (local default) | Required |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` | Cloudinary Dashboard | Required |
| `PREVIEW_URL_SECRET` | Any random string | Required |

Clerk Redirect URLs (set these in .env.local):
```
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/
```

After populating the env, sync the database schema:

```bash
cd apps/web
pnpm prisma db push   # sync schema to NeonDB
# OR for proper migrations:
pnpm prisma migrate dev
```

## Start

```bash
# Start all apps (web on :3000, storybook on :6006)
pnpm dev

# OR start just the web app
cd apps/web && pnpm dev
# → Next.js 15 dev server on http://localhost:3000 (Turbopack, ready ~1439ms)

# OR start just Storybook
cd apps/storybook && pnpm dev
# → Storybook on http://localhost:6006
```

## Verify Primary User Flow

With real Clerk keys and DATABASE_URL set:

1. Open http://localhost:3000 — should see the home/landing page
2. Click Sign Up → complete Clerk registration
3. Redirect to `/projects` — main authenticated area
4. Create a project → verify it persists (Prisma → NeonDB)
5. Check Inngest dev panel at http://localhost:8288 (if running `pnpm dev:webhook`)

**Evidence captured during install:** HTTP 200 on static assets confirmed; Turbopack compiles middleware + pages in ~1439ms; HTTP 500 with full HTML response at root (stub Clerk key expected, proves server is working).

## Verified Commands

- Typecheck: `cd apps/web && pnpm typecheck` — verified, exits 0
- Lint: `pnpm lint` — verified, runs (4 pre-existing Biome warnings)
- Test: not_discovered
- Scoped variants: `pnpm exec biome check <file>` for lint; `cd apps/web && tsc --noEmit` for typecheck

## Sandbox Snapshot

- snapshotId: `x6uexwlt3mxr2jhlsyot:default` — restoring this snapshot reproduces the verified-healthy state from install.

## Known Blockers / Workarounds

- **auth_required_by_user** — Clerk requires a valid publishable key (`pk_test_...` or `pk_live_...`) for the app to serve pages. Stub keys produce HTTP 500 from the Clerk middleware. Workaround: use real Clerk keys from https://clerk.com dashboard. Stack compilation and startup are fully verified.
- **database_not_connected** — DATABASE_URL must be a real NeonDB (or local PostgreSQL) connection string. Prisma client is generated, but `db push` / `migrate` require a live DB. Workaround: create a free NeonDB project at https://neon.tech.
