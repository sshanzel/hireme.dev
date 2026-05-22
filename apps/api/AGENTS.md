# API App

Fastify + Drizzle backend with an event-driven worker.

## Local Commands

```bash
pnpm --filter @hireme/api dev
pnpm --filter @hireme/api dev:worker
pnpm --filter @hireme/api build
pnpm --filter @hireme/api db:generate
pnpm --filter @hireme/api db:migrate
```

The root `api:dev` and `api:worker:dev` scripts set local ports explicitly so the web app can use `localhost:4000` while the worker uses `localhost:8080`.

## Backend Guidelines

- Keep route files thin. Parse, authenticate, validate, and delegate business logic to services.
- Use Zod for structured OpenAI responses with `zodResponseFormat`.
- Use classes to encapsulate state when passing multiple objects around, such as chat sessions.
- Validate all external input at the boundary: HTTP bodies, params, cookies, Pub/Sub payloads, provider responses, and signed URL requests.
- Prefer Drizzle relational queries over manual grouping/mapping when fetching related data.
- Define schema relations with `relations()` from `drizzle-orm`.
- Use `drizzle-kit migrate` for production migrations. Use push only for rapid local experiments.

## Infrastructure And Runtime

- Follow least privilege when changing IAM. Name the specific permissions each service account needs.
- Include reproducible resource dependencies in Pulumi rather than relying on hidden manual setup.
- CI/CD must run Drizzle migrations before deploying new runtime code.
- Keep Cloud Run API and worker resource names stable unless the deployment migration is explicit.

## Security

- Do not leak raw stack traces, provider payloads, cookies, signed URLs, bearer tokens, or secrets in responses or logs.
- Rate-limit expensive unauthenticated and authenticated paths.
- Treat CORS as browser-only protection; do not rely on it as the API authorization boundary.
