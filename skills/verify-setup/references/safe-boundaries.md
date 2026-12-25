# Safe Boundaries & Stand-Ins

Read this reference during `verify-setup` to isolate a **Target** from real user data and irreversible or costly side effects while keeping real services real wherever harmless.

## Core rule

Use the narrowest **Safe boundary** that prevents real harm. Keep local infrastructure real (real database engine, real HTTP server, real worker process, real filesystem) and add a **Stand-in** only when calling the real dependency would harm real users, corrupt shared state, or incur real cost.

## Database & persisted state

Pick the lightest real isolation the stack supports:

| Stack / Store | Default **Safe boundary** |
| --- | --- |
| SQLite / embedded DB | Copy the dev DB file to a session temp path (or create a fresh migrated DB per run). Pass its path via env var. |
| Postgres / MySQL (local or Docker) | Use a dedicated verify database or branch (e.g., `app_verify_<session>`), run migrations once, and seed minimal test records. Drop or reset only what you created. |
| Hosted branchable DB (Neon, Supabase, PlanetScale) | Branch from dev/staging with synthetic data; never point at production. |
| Redis / queues | Dedicated DB index (e.g., `/2`) or key prefix, or a session-local process on an ephemeral port. |
| Filesystem / object storage | Temp directory via `mktemp -d` and env overrides (`HOME`, `XDG_CONFIG_HOME`, `DATA_DIR`); local S3-compatible bucket or filesystem adapter when cloud buckets hold real user files. |

## External side effects (when to add a **Stand-in**)

A **Stand-in** is justified for outbound calls that send real messages, move real money, mutate third-party customer records, or cost money per call:

- **Email / SMS / push notifications:** Capture locally (Mailpit/Mailhog, file sink, or a minimal local HTTP server recording received payloads to JSONL/memory) so a **Real pass** can inspect the exact recipient, subject, body, and links sent.
- **Webhooks / outbound HTTP integrations:** Point the target URL at a tiny local HTTP sink (written in the repo's own language) that logs incoming method, headers, and body and returns a realistic 2xx response.
- **Payments / billing:** Use the provider's official test mode keys and sandbox endpoints, or a local sink when test keys are unavailable.
- **AI / paid APIs:** Use low-cost test models/keys or record-and-replay only when repeated runs would incur meaningful cost or non-determinism blocks verification.

## Auth without real user accounts

Keep real auth middleware active whenever possible:

- Seed a dedicated synthetic test account (e.g., regular user + admin) inside the **Safe boundary** rather than disabling auth globally.
- If the app depends on third-party OAuth or magic links, capture the magic-link email in the local mail sink, or use the provider's test mode / a documented dev-only session helper gated behind an explicit non-production env flag.
- Verify the logged-in flow on the real auth boundary (session cookie / bearer token), not just mocked client state.

## Process lifecycle & parallel safety

Multiple agents or worktrees may verify at the same time, and the user may already have a dev server running:

- Assign explicit non-colliding ports (via env vars like `PORT` or probing a free port) instead of assuming default ports belong to you.
- Capture PIDs at spawn (e.g., `echo $! > "$RUN_DIR/app.pid"`) and stop only those PIDs (and their child process group) on teardown.
- Never kill by process name or broad pattern (`pkill -f`, `killall`).
- Record session state (ports, PIDs, temp dirs, log paths) under one session directory so cleanup is exact and inspectable.
