# Codebase Map

| Directory | Purpose |
|---|---|
| `apps/web` | Main Next.js 15 App Router application — auth, API, pages, background jobs |
| `apps/web/app` | Route groups and pages (App Router): `(home)/`, `api/`, `projects/` |
| `apps/web/modules` | Domain feature modules: `home/`, `projects/`, `messages/`, `usage/`, `layout/` |
| `apps/web/trpc` | tRPC setup, routers, and context for end-to-end type-safe API layer |
| `apps/web/inngest` | Inngest background job definitions and client configuration |
| `apps/web/prisma` | Prisma schema, migrations, and seed scripts for PostgreSQL/NeonDB |
| `apps/storybook` | Storybook component playground with 60+ stories for the design system |
| `packages/design-system` | Shared UI component library — Shadcn/Radix UI + Tailwind CSS 4 |
| `packages/typescript-config` | Shared TypeScript configurations (base, nextjs, react-library) |
| `.github/workflows` | CI workflows (none active yet — flagged as TODO in README) |
