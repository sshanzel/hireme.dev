# Monorepo Migration Notes

This repository was created by combining the prior Hireme.dev app repositories into one root workspace.

## Previous Remotes

- `apps/web` was previously `git@github.com:sshanzel/core-web.git`
- `apps/api` was previously `git@github.com:sshanzel/core-api.git`

The monorepo keeps deployed resource names such as `core-api`, `core-worker`, and Artifact Registry `core-api` stable to avoid infrastructure replacement during the source layout migration.
