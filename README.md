<img src="assets/icon.svg" width="64" height="64" alt="">

# verify-anything

Make any repo impossible to "ship blind."

Two small, pure-Markdown skills inspired by **T3 Code's** verification culture — where agents don't stop at *"tests pass."* They actually run the app as a user would, click through the flow, inspect how it looks, check the backend, and account for every surface before claiming something works.

No runner framework. No test/scenario lock-in. No giant rulebooks.

## The whole secret

T3 Code's verification feels unusually strong because of two things working together:

1. **The app is easy and safe to run.** Isolated state, clear startup, free/local stand-ins for paid or external deps, and zero risk to live data.
2. **Skipping real-app proof is unacceptable.** A short, always-loaded stance in `AGENTS.md` (with `CLAUDE.md` pointing to `@AGENTS.md`) keeps every agent honest on every task — even tiny changes.

Everything else is just making those two things true in *your* repo, whether it's a web app, CLI, API, mobile app, desktop app, or something deployed to a preview/staging URL.

## Skills

| Skill | What it does |
| --- | --- |
| [`skills/verify-setup`](skills/verify-setup/SKILL.md) | Sets up verification in any repo. Thinks through it with you (or decides everything if you'd rather not), **makes the app easy and safe to run on the first pass**, and leaves behind only the minimal Markdown that earns its keep. |
| [`skills/verify`](skills/verify/SKILL.md) | The verification mindset for any change: *"tests pass" is not evidence.* Run the real surface as a user would, inspect UI and backend behavior, hit every surface, and improve the setup deliberately when something feels rough. |

## Install

```sh
npx skills add atpaawej/verify-anything
```

Or paste this prompt into your AI agent:

> Install the `verify-setup` and `verify` skills from `https://github.com/atpaawej/verify-anything` into this repository's skills directory (`.agents/skills/`, `.claude/skills/`, or `.cursor/skills/` — whichever this repo uses), then run `verify-setup`.

## Quick start

1. Run **`verify-setup`** once in your repo.
2. Let the agent think through your repo with you (or tell it to decide everything). It will leave behind only what your repo actually needs — typically a tiny local verify skill and a few sharp lines in `AGENTS.md`.
3. From then on, every change gets proved on the real thing — and whenever verification feels awkward or misses something, tighten the setup deliberately over time.

## License

MIT — see [LICENSE](LICENSE).
