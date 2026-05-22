# Hireme.dev Monorepo

pnpm-managed monorepo for the Hireme.dev platform.

## Structure

- `apps/api/` - Fastify backend, Drizzle migrations, API worker, and service code
- `apps/web/` - Next.js web app
- `infra/` - Pulumi infrastructure
- `packages/shared/` - Placeholder for future shared schemas and types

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
pnpm format:check
```

`pnpm dev` runs the Tilt-based local environment when Tilt is installed.
