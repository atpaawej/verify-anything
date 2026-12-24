---
name: verify-setup
description: Set up verification in a repo that lacks an easy, safe, repeatable way for agents to run a real pass on the app.
---

# Verify Setup

Make this repo easy and safe for an agent to run a **real pass** on, and leave behind minimal always-loaded guidance so future tasks prove changes on the real app before claiming done.

Follow [`verify`](../verify/SKILL.md) and [`GLOSSARY.md`](../../GLOSSARY.md) for the canonical vocabulary and safety rules. Tailor every decision to this repo's surfaces, targets, and real risks.

## 1. Inspect and align

Inspect code, scripts, and docs first. Surface only real trade-offs the repo cannot answer (e.g., local dev vs. preview/staging **target**, auth without real user accounts, which dependencies actually need a **stand-in**). Decide together with the user; if the user prefers not to decide, make the simplest sensible call.

**Done when:** every **surface**, the **target**, the **safe boundary**, and any dependency needing a **stand-in** are known.

## 2. Remove friction in the repo

Make verification fast and safe directly in the repo instead of merely describing a painful workflow:

- Provide one clear start path against the real **surface** (dev server, built binary, simulator, or preview/staging URL) and define the **readiness signal**.
- Keep runs inside a **safe boundary** (separate database branch, copied state, or test accounts/targets) while keeping real services real wherever harmless. Add a **stand-in** only for calls that would harm real users, corrupt state, or incur real cost.
- Check that you can drive every **surface** (shell covers CLIs and APIs; UI, mobile, and desktop need a driver). Prefer your harness's built-in tool first; if none is available, offer to install or configure one (e.g., Playwright MCP or Chrome DevTools MCP for web, or a simulator/device driver for mobile).
- Make cleanup target only spawn-captured or session-owned processes.
- Keep any code or config edits strictly as small as needed to unlock safe verification.

**Done when:** the app starts cleanly to its **readiness signal** inside a **safe boundary**, each **surface** has a usable driver, and real user data and irreversible side effects stay protected — or each remaining blocker is explicitly named.

## 3. Leave behind minimal guidance

Create files lazily — only what earns its keep for a cold agent:

1. **A short repo-local verify skill** (e.g., `.agents/skills/verify/SKILL.md`, matching the repo's convention) holding only what a cold agent would get wrong: how to start, wait for the **readiness signal**, stay inside the **safe boundary**, which driver to use per **surface**, run a **real pass**, inspect UI and backend state, and stop safely.
2. **A few sharp, always-loaded lines in `AGENTS.md`** (with `CLAUDE.md` importing `@AGENTS.md` if the repo uses it):
   - Point to the local verify skill.
   - Require a **real pass** on every affected **surface** before claiming done (a passing build or test is never **proof**).
   - State the concrete **safe boundary** and process rule (stop only owned PIDs).
   - Name every **surface** the product ships.

Add deeper docs (such as `docs/testing.md` or a PR Verification/Surfaces section) only when the repo is genuinely complex enough to need them.

**Done when:** a cold agent loading `AGENTS.md` can locate the verify instructions, see every **surface**, and know what counts as **proof**.

## 4. Prove the setup once

Execute the exact setup you wrote before handing back:

1. Start the app using the documented path and wait for the **readiness signal**.
2. Complete one **real pass** on a user-facing flow and observe the result.
3. Verify cleanup stops only what you started and preserves observed evidence and live state.
4. Fix any inaccuracy you hit and re-run the affected step.

**Done when:** the setup ran end-to-end once without manual rescue, and your final report names what was proved and what could not be verified locally.
