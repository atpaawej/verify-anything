---
name: verify
description: Verify a change with a real pass on every affected surface before claiming done, or deliberately tighten a repo's verification setup when a run reveals friction or a gap.
---

# Verify

A passing build or test is never **proof**. Prove a change works with a **real pass** on every affected **surface**, **isolated** from live data, and report exactly what you observed.

## Vocabulary

- **Surface:** anywhere a user or caller touches the product (web UI, desktop, mobile, CLI/TUI, API, SDK, agent/MCP tools).
- **Real pass:** launching the real app and walking the changed flow end-to-end as a user would — interacting with the rendered UI, running the built command, or sending the real request — and checking persisted or backend state.
- **Proof:** the concrete evidence from a real pass (command/flow exercised, observed state change, before/after captures for visual changes, short recording for motion/timing).
- **Isolated:** running on ephemeral state, copied fixtures, or local fakes/replays so live user data and paid/external systems stay untouched.
- **Permanent test:** code committed to the test suite to guard a future regression. Proof and permanent tests are separate.

## Verify a change

1. **Load local guidance.** Read the repo's verification instructions (`AGENTS.md`, `CLAUDE.md`, or its local verify skill). Done when you know the start command, isolation boundary, readiness signal, and full list of surfaces — or you know the repo lacks them (in which case invoke `verify-setup` or do the minimal safe setup first).
2. **Isolate and manage lifecycle.** Run on isolated state with local fakes/replays for paid or external calls. Capture PIDs at spawn and stop only what you started (never kill by pattern like `pkill -f`). Keep the app running while the user is actively inspecting or iterating.
3. **Pick the real target.** Use the local dev server or built binary by default; use a preview deployment or staging URL when behavior depends on real hosting, auth redirects, webhooks, or edge middleware.
4. **Run a real pass.** Exercise the exact flow you changed:
   - **UI:** inspect the rendered result, click through the controls, fill forms, and check layout, hierarchy, alignment, and ergonomics. Confirm the backend or persisted state updated — verify past toasts and optimistic updates. Fix layout, interaction, or state defects you observe before handing back.
   - **CLI / TUI / API:** run the built command or real request and inspect stdout, stderr, exit code, and real side effects (files written, rows changed, events emitted).
5. **Account for every surface.** For each surface the product ships, either verify it with a real pass or state the concrete product reason it does not apply (skip bare `"N/A"` or `"deferred"`). Done when zero surfaces are unaccounted for.
6. **Keep permanent tests lean.** Record your proof without automatically adding a test. Commit a permanent test only when it guards a realistic regression that types, schemas, lint, and existing checks miss.
7. **Report proof honestly.** State the target used, what you ran or clicked, what you observed, visual before/after captures where relevant, permanent tests kept (or `none`), and anything left unchecked with the reason.

## Improve the setup (deliberate pass)

When a run exposes friction — flaky startup, missing seed data, an undocumented surface, a trap that wasted time, or an escaped bug — surface it and tighten the setup in a separate, reviewable edit rather than silently mutating rules mid-task:

- Remove friction in the app or dev setup first; add prose only for traps the environment cannot express.
- Keep `AGENTS.md` and the local verify skill short — cache only what a cold agent would get wrong without it.
