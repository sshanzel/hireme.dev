# Shared Package

Owns cross-app Zod schemas, constants, and exported TypeScript types when API and web both consume the same contract.

## Guidelines

- Keep shared contracts transport-focused. Internal database lifecycle details belong in API modules unless exposed through an API response.
- Export option arrays as `as const` tuples and derive typed unions from them.
- Avoid compatibility aliases or shadow fields unless a transition window is explicitly requested.
- Add focused tests when schemas gain meaningful parsing, enum, or discriminated-union behavior.

## Commands

```bash
pnpm --filter @hireme/shared typecheck
```
