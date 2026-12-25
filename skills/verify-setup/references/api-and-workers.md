# APIs, Workers & Event-Driven Services

Read this reference when the repo ships an HTTP/GraphQL/gRPC API, webhook receiver, background worker, queue consumer, or scheduled job.

## How a dev actually verifies it

Starts the real service against a local database/queue, sends real HTTP/RPC requests or enqueues real jobs/events, reads structured service logs, checks the response payload, and queries persisted DB rows or captured outbound calls.

## Target & readiness signal

- **Target:** Local service process connected to a real local DB/queue inside the **Safe boundary**.
- **Readiness signal:** Health/readiness endpoint returns 2xx confirming config loaded, DB connected, and migrations applied (for workers: process started, queue/subscription attached, heartbeat or ready log emitted).

## Safe boundary

- Follow [`safe-boundaries.md`](safe-boundaries.md): dedicated DB/schema or copied DB file, isolated queue prefix/DB index, synthetic API keys/test accounts, and local HTTP sinks for outbound webhooks, emails, and third-party mutations.

## Driver & observation pair

- **Drive:** Shell HTTP/RPC client (`curl`, `httpie`, `grpcurl`) or a tiny repo-local trigger script for enqueuing jobs, sending signed test webhooks, or invoking a cron handler on demand.
- **Observe response & logs:** Check HTTP/RPC status codes, exact response headers/body, and correlated request/job logs (especially error paths and validation failures).
- **Observe side effects:** Query the DB directly (read-only verification query), inspect queue/job status until terminal state (`completed` / `failed`), and inspect any local sink payload for emitted webhooks/emails.

## Common agent traps

- Asserting only `200 OK` without inspecting the response body or persisted DB row.
- Returning before an async worker actually processes the enqueued job (missing a poll/wait for terminal state).
- Testing only the happy path while skipping auth failure, invalid input, missing record, or idempotency/duplicate delivery.
- Forgetting webhook signature verification headers or firing real outbound webhooks to live third-party endpoints.
