# Web App

Next.js + React app for Hireme.dev.

## Local Commands

```bash
pnpm --filter @hireme/web dev
pnpm --filter @hireme/web lint
pnpm --filter @hireme/web build
```

## Implementation Guidelines

- Use React Query for fetching and mutations; avoid raw `fetch` calls in components.
- Use arrow functions when declaring functions inside components.
- Use the shared `cn` helper when merging class names.
- Prefer existing UI primitives before creating new ones.
- Require confirmation before destructive actions.
- Keep clickable controls accessible and visibly interactive.
- Preserve layout during loading states with skeletons where possible.
- Clean up timers, sockets, subscriptions, object URLs, listeners, and deferred callbacks.

## Product UI Design

- Treat dashboard, profile, coaching, settings, and public profile screens as product surfaces, not marketing pages.
- Keep operational UI compact, scannable, and built for repeated use.
- Use icons for tool actions when an obvious icon exists.
- Avoid card-heavy chrome around routine page sections.
- Match page density and spacing to the surrounding app before adding a new visual treatment.
- Product copy should describe the real object or workflow rather than placeholder states.

## Future Improvement Note

The bio chat can reuse the same retrieved stories across related questions. If improving that flow, consider tracking recently used contexts, deprioritizing repeated chunks, or acknowledging repeated evidence naturally in the assistant response.
