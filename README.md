<p align="center">
  <img src="assets/banner.svg" width="100%" alt="verify-anything — Make AI agents prove every change on the real app">
</p>

<h1 align="center">verify-anything — Real-App Verification Skills for AI Coding Agents</h1>

<p align="center">
  <a href="https://github.com/atpaawej/verify-anything/stargazers"><img src="https://img.shields.io/github/stars/atpaawej/verify-anything?style=flat-square&color=3fb950&labelColor=161b22" alt="GitHub stars"></a>
  <a href="https://atpaawej.github.io/verify-anything/"><img src="https://img.shields.io/badge/docs-GitHub_Pages-3fb950?style=flat-square&labelColor=161b22" alt="Documentation site"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-8b949e?style=flat-square&labelColor=161b22" alt="MIT License"></a>
  <a href="skills/"><img src="https://img.shields.io/badge/skills-2_Markdown_files-58a6ff?style=flat-square&labelColor=161b22" alt="2 Markdown skills"></a>
</p>

**`verify-anything`** (by [atpaawej](https://github.com/atpaawej/verify-anything)) is a pair of pure-Markdown AI agent skills inspired by **T3 Code's** verification culture. Plug them into any repo so your AI coding agent runs the real app, clicks through the changed flow, inspects the rendered UI, and checks persisted backend state before calling a task done.

> Docs & overview: [atpaawej.github.io/verify-anything](https://atpaawej.github.io/verify-anything/) · Domain terms: [GLOSSARY.md](GLOSSARY.md)

---

## Install

```sh
npx skills add atpaawej/verify-anything
```

Or paste this straight into your AI agent:

```text
Run `npx skills add atpaawej/verify-anything` to install the skills, then run `verify-setup`.
```

Works with **T3 Code**, **Claude Code**, **Cursor**, **Codex**, **OpenCode**, and any coding agent that supports skills or `AGENTS.md`.

---

## Why this exists

| Typical AI agent | With `verify-anything` |
| --- | --- |
| Runs unit tests and says *"Done! Tests pass."* | Launches the real app inside a safe boundary and walks the flow like a user |
| Stops at a toast, a compile, or mocked output | Checks rendered UI **and** persisted backend state |
| Fixes web and forgets CLI, mobile, or API | Accounts for **every surface** the product ships |
| Touches your live DB or runs `pkill -f` | Uses a DB branch/copied state, keeps harmless services real, and kills only owned PIDs |
| Adds brittle one-off tests for tiny fixes | Keeps proof separate from permanent tests |

---

## How it works

T3 Code's verification works because of two simple habits:

1. **Make the app easy and safe to run.** Clear startup, a real readiness signal, and a safe boundary (DB branch, copied state, or test targets) — using stand-ins only when real calls are harmful, irreversible, or costly.
2. **Make skipping real-app proof unacceptable.** A few sharp, always-loaded lines in `AGENTS.md` (with `CLAUDE.md` importing `@AGENTS.md`) keep every agent honest on every task — even tiny edits.

These two skills bring that exact habit to any repo:

| Skill | Job |
| --- | --- |
| [`verify-setup`](skills/verify-setup/SKILL.md) | Inspects your repo, loads **only the matching surface playbooks** ([`references/`](skills/verify-setup/references/)) and safe-boundary patterns, **removes startup and isolation friction on the first pass**, leaves behind a minimal local verify skill + `AGENTS.md` lines from [`templates/`](skills/verify-setup/templates/), and runs the setup once to prove it works. |
| [`verify`](skills/verify/SKILL.md) | The verification discipline for any change: *"tests pass" is never proof.* Run a real pass on every affected surface, verify backend side effects, keep permanent tests lean, and tighten the setup deliberately when a run reveals friction. |

### Surface playbooks (loaded on demand by `verify-setup`)

- [`safe-boundaries.md`](skills/verify-setup/references/safe-boundaries.md) — DB isolation, local sinks for harmful/costly calls, synthetic auth, and PID-owned cleanup
- [`web-and-fullstack.md`](skills/verify-setup/references/web-and-fullstack.md) · [`api-and-workers.md`](skills/verify-setup/references/api-and-workers.md) · [`cli-and-tui.md`](skills/verify-setup/references/cli-and-tui.md) · [`library-and-sdk.md`](skills/verify-setup/references/library-and-sdk.md)
- [`desktop-and-mobile.md`](skills/verify-setup/references/desktop-and-mobile.md) · [`data-and-pipelines.md`](skills/verify-setup/references/data-and-pipelines.md) · [`plugins-and-extensions.md`](skills/verify-setup/references/plugins-and-extensions.md)

---

## Works for anything you ship

- **Web apps** — real browser pass, layout/ergonomics check, before/after captures
- **CLIs & TUIs** — freshly built binary in an isolated temp dir, stdout/stderr/exit code
- **APIs & backends** — real requests inside a safe boundary (real DB branch or copied state)
- **Mobile & desktop** — real simulator, emulator, or app build
- **Preview & staging** — when hosting, auth redirects, webhooks, or edge behavior matter

---

## FAQ

**What is `verify-anything`?**
`verify-anything` (by [atpaawej](https://github.com/atpaawej/verify-anything)) is an open-source, MIT-licensed pair of pure-Markdown skills (`verify-setup` and `verify`) that make AI coding agents verify every change on the real running app instead of stopping at unit tests.

**How is `verify-anything` different from unit tests?**
Unit tests are permanent automated checks committed to the repo. `verify-anything` produces concrete proof from a real pass on the live target inside a safe boundary — checking rendered UI and persisted backend state — while keeping permanent tests lean.

**Which AI coding agents are supported?**
T3 Code, Claude Code, Cursor, Codex, OpenCode, and any coding agent that supports Markdown skills or `AGENTS.md`.

---

## License

MIT — see [LICENSE](LICENSE).
