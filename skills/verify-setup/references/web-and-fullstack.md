# Web & Full-Stack Verification

Read this reference when the repo ships a browser UI (`web`), SPA, SSR app, or a full-stack app combining UI + API + DB + workers.

## How a dev actually verifies it

Starts the real dev server (and API/DB/worker processes when full-stack), opens the page in a real browser, walks the changed user flow, inspects rendered UI and Console/Network errors, reloads to confirm persistence, and checks backend/DB/worker side effects.

## Target & readiness signal

- **Target:** Local dev server (or production-like local build when SSR/bundling/middleware is affected). Use a preview deployment or staging URL when behavior depends on real hosting, OAuth redirects, webhooks, or edge middleware.
- **Readiness signal:** Wait for an HTTP response from the real app route (or `/health` that checks DB connectivity and migrations) **and** confirm the frontend bundle renders without boot errors. An open port alone is not ready.
- For full-stack repos, require readiness on **every** process in the flow (DB → API/migrations → worker → web).

## Safe boundary

- Isolate DB state, auth accounts, and outbound side effects per [`safe-boundaries.md`](safe-boundaries.md).
- Keep the real API, real router, real auth middleware, and real DB running. Replace outbound email/webhooks/payments with local sinks or sandbox modes so you can inspect what was actually sent.

## Driver & observation pair

- **Drive:** Prefer the harness's built-in browser tool. If unavailable, offer to install or configure Playwright MCP or Chrome DevTools MCP. Drive by accessible role/label locators over raw coordinates.
- **Observe UI:** Check rendered layout, spacing, alignment, overflow, responsive viewports where relevant, interactive states (loading, empty, error, success), and console + failed network requests. Capture screenshots for visual changes (before/after when modifying existing UI).
- **Observe backend state:** Confirm mutations persisted past optimistic UI updates and toasts: reload the page and inspect the API response, DB row, server log, or captured sink payload.

## Common agent traps

- Stopping at a success toast or optimistic render instead of reloading and verifying persisted state.
- Ignoring browser console errors, hydration warnings, or 4xx/5xx responses in background requests.
- Letting Vite/Next/webpack serve a stale process on a port owned by the user's running dev server.
- Calling a UI change done without checking the affected API/worker logs or DB state when a full-stack flow fails silently.
- Leaving auth walls unsolvable for a cold agent (missing seeded test credentials or captured magic-link sink).
