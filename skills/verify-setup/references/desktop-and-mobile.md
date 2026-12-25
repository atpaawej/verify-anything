# Desktop & Mobile Verification

Read this reference when the repo ships a native/cross-platform desktop app (Electron, Tauri, macOS, Windows, Linux) or mobile app (iOS, Android, React Native, Expo, Flutter).

## How a dev actually verifies it

Builds and launches the real app inside a local simulator, emulator, or app window, interacts through changed screens and controls, watches device/app logs for crashes or warnings, and verifies persisted local/backend state.

## Target & readiness signal

- **Target:** Local simulator/emulator build or locally launched desktop app binary connected to a safe backend target.
- **Readiness signal:** Simulator/emulator is booted, app process is launched with the freshly built bundle/binary, and the initial screen is rendered and responsive (for hot-reload stacks like Expo/Electron, confirm the JS bundle finished loading with zero fatal red-box/error overlay).

## Safe boundary

- Point the app's backend/API URL at a local/staging target inside the **Safe boundary** ([`safe-boundaries.md`](safe-boundaries.md)).
- Use a dedicated simulator/emulator profile or temp app data directory so runs stay clear of personal signed-in accounts, keychains, and real push tokens.

## Driver & observation pair

- **Drive:** Prefer the harness's built-in device/desktop driver first. If none exists, document or offer to configure a platform driver (e.g., `xcrun simctl` + UI automation on iOS, `adb` / Maestro on Android, Playwright for Electron, or OS accessibility automation for desktop).
- **Observe:** Capture screenshots of changed screens, inspect accessibility/view hierarchy, watch native/JS logs (`adb logcat`, simulator logs, Electron stdout/stderr), and confirm persisted storage or backend API updates after app relaunch/backgrounding when relevant.

## Common agent traps

- Treating a green compile or bundler check as **Proof** that navigation, gestures, permissions, or layout work on device.
- Running against an old installed app binary instead of reinstalling/reloading the new build.
- Missing platform tooling (no simulator runtime or headless display) — name the exact missing prerequisite as a blocker instead of faking a pass.
