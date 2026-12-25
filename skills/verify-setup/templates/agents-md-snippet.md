## Verification

- **Surfaces:** `<list every surface the product ships, e.g., web UI, HTTP API, CLI, worker>`
- Before claiming a change is done, load `<path-to-local-verify-skill>` and run a **real pass** on every affected surface. A passing build or test is never **proof**.
- For every other surface, either run a real pass or state the concrete product reason it does not apply.
- **Safe boundary:** `<one-line summary, e.g., isolated temp DB + local webhook sink; never touch live data or external accounts>`.
- Capture PIDs at spawn and stop only processes you started (never `pkill -f`).
