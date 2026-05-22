# Infra Module

Pulumi TypeScript owns deployable GCP resources for Hireme.dev.

## Guidelines

- Preserve existing production resource names such as `core-api`, `core-worker`, and Artifact Registry `core-api` unless a migration is explicitly planned.
- Keep deployment config and GitHub Actions paths aligned with the monorepo layout.
- Prefer request-based Cloud Run settings and scale-to-zero unless product latency or worker behavior justifies idle cost.
- Grant only the IAM roles required by each runtime or deploy identity.
- Treat image names, Pub/Sub topic names, Cloud Run service names, and bucket names as cross-system contracts.

## Commands

```bash
pnpm --filter hireme-infra build
pnpm --filter hireme-infra preview
pnpm --filter hireme-infra up
```
