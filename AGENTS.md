# Hireme.dev Monorepo

pnpm-managed monorepo for the Hireme.dev platform.

## Structure

- `apps/api/` - Fastify backend, Drizzle migrations, API worker, and service code
- `apps/web/` - Next.js web app
- `infra/` - Pulumi infrastructure for GCP
- `packages/shared/` - Shared Zod schemas and TypeScript types when contracts are used by more than one app

## Tech Stack

- Runtime: Node 22
- Package manager: pnpm 10 workspaces
- API: Fastify, Drizzle, PostgreSQL, Pub/Sub worker
- Web: Next.js, React, TanStack Query, Tailwind CSS
- Infra: Pulumi TypeScript on GCP

## Key Commands

```bash
pnpm install
pnpm dev:check
pnpm dev:env
pnpm db:up
pnpm db:migrate
pnpm api:dev
pnpm api:worker:dev
pnpm web:dev
pnpm --filter @hireme/api build
pnpm --filter @hireme/web lint
pnpm --filter @hireme/web build
pnpm --filter hireme-infra build
```

## Core Principles

- Keep dependencies where they are used. Root dependencies are only for shared tooling.
- Keep route/controller files thin. Validate and normalize at the edge, then delegate to services.
- If both API and web depend on a contract, move it to `packages/shared` instead of duplicating it.
- Keep infrastructure resource names stable unless a deliberate migration is planned.
- Preserve local developer state. Do not stage `.env` files, `settings.local.json`, build outputs, or generated caches.
- Prefer targeted changes over broad rewrites. This repo is early but should still keep behavior changes separate from structural migrations.

## Code Style

- Use TypeScript strictness and explicit boundary validation.
- Prefer clear names and small functions over comments.
- Use `const` unless reassignment is required.
- Use type-only imports for type-only values.
- Avoid broad ESLint disables and stray debug logging.
- Normalize unknown errors before returning or logging user-facing messages.

## Review-Learned Guardrails

- Check shared contract drift before review: schemas, response shapes, limits, status values, and option lists should not diverge between layers.
- Make user actions and webhook/background processing idempotent where retries are plausible.
- Clean up frontend runtime work such as timers, listeners, sockets, object URLs, and deferred callbacks.
- Use generated Drizzle migrations for schema changes unless explicitly directed otherwise.
- Treat auth, cookies, CORS, WebSocket origin handling, signed URLs, and provider callbacks as trust-boundary work.

## Package Guidance

- Read `apps/api/AGENTS.md` before changing backend, database, worker, Pub/Sub, OpenAI, or storage code.
- Read `apps/web/AGENTS.md` before changing the Next.js app or UI.
- Read `infra/AGENTS.md` before changing Pulumi or deployment workflows.
- Read `packages/shared/AGENTS.md` before adding shared contracts.
