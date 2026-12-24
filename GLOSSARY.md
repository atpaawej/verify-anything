# Verify Anything

Domain language for proving code changes work on the real application without risking real user data or over-mocking harmless systems.

## Language

**Surface**:
Anywhere a user or caller touches the product, such as a web UI, desktop app, mobile app, CLI, API, SDK, or agent tool.
_Avoid_: layer, tier, component

**Target**:
The running instance a **Real pass** executes against, such as a local dev server, built binary, preview deployment, or staging instance.
_Avoid_: setup, test runner

**Readiness signal**:
The observable condition confirming a **Target** is actually usable for a **Real pass**, not merely that a process started.
_Avoid_: port open, server up

**Real pass**:
Exercising a changed flow end-to-end on a real **Target** as a user would, including its visible and persisted outcomes.
_Avoid_: smoke test, sanity check, manual check

**Proof**:
The concrete, observed evidence from a **Real pass** showing a change works on a **Surface**.
_Avoid_: green build, tests pass, verification result

**Permanent test**:
Automated test code committed to the repository to catch future regressions, distinct from **Proof**.
_Avoid_: proof test, regression proof

**Keep bar**:
The standard requiring that a **Permanent test** catch a realistic regression missed by types, schemas, lint, and existing checks.
_Avoid_: coverage target, test requirement

**Safe boundary**:
A **Target**'s separation from real user data and irreversible or costly side effects — such as a database branch, copied state, or test account — while keeping real services real wherever harmless.
_Avoid_: full mock, sandbox everything, isolation at all costs

**Stand-in**:
A fake, mock, or replay substituted for a real dependency strictly when calling the real one would harm real users, corrupt state, or incur real cost.
_Avoid_: default mock, stub everything
