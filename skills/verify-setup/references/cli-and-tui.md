# CLI & TUI Verification

Read this reference when the repo ships a command-line tool, terminal UI (TUI), code generator, or build tool.

## How a dev actually verifies it

Builds the current binary from source, runs it in a scratch directory against representative sample inputs/repos, checks stdout, stderr, exit code, and inspects any files created or modified.

## Target & readiness signal

- **Target:** Freshly built binary (or exact entrypoint the user installs) invoked directly from shell.
- **Readiness signal:** Build succeeds and the invoked binary path resolves to the newly built artifact (confirm timestamp, path, or `--version`/dev build marker so you are not running a globally installed stale copy).

## Safe boundary

- Run inside a temp working directory (`mktemp -d`) with fixture files/repos.
- Override user-scoped config/cache paths (`HOME`, `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_CACHE_HOME`) so runs never mutate the user's real dotfiles, tokens, or history.
- For commands that talk to remote APIs, point at a local sink or test target per [`safe-boundaries.md`](safe-boundaries.md).

## Driver & observation pair

- **Drive:** Shell invocation covering real flags, stdin, pipes, and non-zero error cases. Use a PTY driver (e.g., `script`, `expect`, or harness PTY) when testing interactive prompts or full-screen TUIs.
- **Observe:** Check stdout, stderr (make sure errors are clear and actionable), exact exit code, and resulting filesystem diff/tree or serialized output files.
- Prefer machine-readable flags (`--json`, `--dry-run`) where the CLI already supports them, in addition to verifying human-readable output when formatting changed.

## Common agent traps

- Accidentally running a globally installed copy on `$PATH` instead of the freshly built binary.
- Hanging forever on an interactive prompt when stdin is closed or non-TTY.
- Mutating the repo working tree or the user's real `~/.config` instead of a temp dir.
- Checking only exit code `0` without inspecting stdout/stderr or the actual files written.
