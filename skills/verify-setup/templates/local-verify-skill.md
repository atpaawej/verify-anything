---
name: verify
description: Run a real pass on this repo's surfaces inside a safe boundary before claiming a change is done.
---

# Verify <repo-name>

A passing build or test is never **proof**. Prove every change with a **real pass** on each affected **surface**, inside the **safe boundary** below, and report exactly what you observed.

## Surfaces & drivers

| Surface | Target | Driver | What to observe |
| --- | --- | --- | --- |
| `<e.g., web>` | `<e.g., local dev server on $WEB_PORT>` | `<e.g., built-in browser / Playwright MCP>` | `<rendered UI, console/network errors, reload persistence>` |
| `<e.g., api>` | `<e.g., local API on $API_PORT>` | `<e.g., curl>` | `<status, response body, logs, DB row>` |

## Safe boundary

- **Data / state:** `<e.g., copied SQLite DB in $RUN_DIR/app.db | verify DB branch | temp HOME>`
- **Stand-ins (only what is harmful/costly):** `<e.g., local mail/webhook sink on $SINK_PORT | none>`
- **Auth:** `<e.g., seeded test user credentials env/script>`

## Start & readiness signal

1. Start:
   ```sh
   <single deterministic start command using non-colliding ports and saving PIDs>
   ```
2. Wait for readiness signal:
   ```sh
   <real readiness check, e.g., curl -fsS http://127.0.0.1:$API_PORT/health>
   ```

## Real pass & state inspection

- `<exact user-facing flow or command to run on each surface>`
- `<how to inspect persisted backend state / logs / captured sink payloads>`

## Stop safely

```sh
<stop only session-owned PIDs saved at spawn; never kill by pattern>
```

## Traps

- `<only non-obvious gotchas a cold agent would hit without this file>`
