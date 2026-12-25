# Plugins & Extensions Verification

Read this reference when the repo ships a browser extension, IDE plugin, CMS/Slack/Discord app, or any addon that runs inside a host application.

## How a dev actually verifies it

Builds the plugin, loads it into a real local/test host instance (browser profile, extension dev host, sandbox workspace/server), triggers the changed command/event/UI, and checks both host logs and extension side effects.

## Target & readiness signal

- **Target:** Built extension/plugin loaded inside an isolated host instance (e.g., temporary Chromium profile with unpacked extension, VS Code Extension Development Host, test workspace/bot).
- **Readiness signal:** Host confirms the extension activated/registered without load errors, manifest/permission warnings, or stale version numbers.

## Safe boundary

- Use a dedicated host profile, test workspace, or sandbox tenant so real user tabs, settings, channels, or customer workspaces stay untouched.
- Follow [`safe-boundaries.md`](safe-boundaries.md) for any external APIs the plugin calls.

## Driver & observation pair

- **Drive:** Automate the host where supported (e.g., Playwright with `--load-extension` for Chromium extensions, test workspace CLI/webhook sender for bot plugins).
- **Observe:** Check host console/extension logs (background worker, content script, popup), rendered extension UI, permissions requested, and persisted host/backend state.

## Common agent traps

- Testing plugin logic standalone while missing manifest errors, CSP blocks, or host permission rejections.
- Assuming a background service worker stayed alive or reloaded after rebuilding instead of verifying the active version in the host.
- Running inside the user's primary browser profile or live Slack/Discord workspace.
