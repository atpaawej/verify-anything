# Data & Pipeline Verification

Read this reference when the repo ships ETL/ELT jobs, SQL/dbt models, batch processors, scrapers, or ML/analytics pipelines.

## How a dev actually verifies it

Runs the pipeline on a small, representative slice of data inside an isolated output schema/directory, checks job logs and execution metrics, and inspects the actual output tables, rows, files, or artifacts.

## Target & readiness signal

- **Target:** Local runner or dev warehouse/schema executing against a small representative input slice (not full production volume).
- **Readiness signal:** Job completes with terminal success status, output table/partition/file is materialized with fresh timestamps, and upstream dependency checks pass.

## Safe boundary

- Follow [`safe-boundaries.md`](safe-boundaries.md): write outputs to a scratch schema/prefix/temp directory so real production tables, buckets, and dashboards stay untouched.
- Never run destructive backfills or full-table overwrites against shared environments.

## Driver & observation pair

- **Drive:** Single command running only the changed stage/model/DAG node (plus downstream dependents if schema changed) on the sample slice.
- **Observe:** Inspect output schema, row counts (before vs. after), null/duplicate rates, a handful of real sample rows, and runtime errors/warnings in logs. Re-run once when verifying idempotency.

## Common agent traps

- Reporting success because the script exited `0` while writing 0 rows or silently dropping/duplicating records.
- Mutating shared staging/prod tables because an output schema env var defaulted to production.
- Taking hours on full production volume instead of wiring a fast representative sample slice.
