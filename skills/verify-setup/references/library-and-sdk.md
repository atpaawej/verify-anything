# Library & SDK Verification

Read this reference when the repo ships a reusable library, SDK, framework package, or module consumed by other code.

## How a dev actually verifies it

Imports the local package through its real public entrypoint (as a consumer would) in a small runnable example, REPL, or scratch consumer script, exercises the changed API, and inspects the real returned values, thrown errors, and side effects.

## Target & readiness signal

- **Target:** The built package artifact (or exact export map / compiled entrypoint consumers import), not only internal source files.
- **Readiness signal:** Package builds/compiles cleanly and a consumer resolves the local package via its declared exports (`exports`, `main`, `module`, Python editable/wheel install, Go module replace, Cargo path dep).

## Safe boundary

- For SDKs that wrap external APIs, point at the provider's sandbox/test environment or a local HTTP sink per [`safe-boundaries.md`](safe-boundaries.md).
- Run scratch consumer scripts in a temp dir so generated lockfiles or artifacts stay out of the repo.

## Driver & observation pair

- **Drive:** Minimal scratch script or existing example app importing only public exports (exercising both normal inputs and invalid/edge inputs).
- **Observe:** Returned values, error types/messages, type compatibility from the consumer's perspective (e.g., strict `tsc --noEmit` in consumer code for TS packages), emitted HTTP requests (for API SDKs), and zero unintended global state/warnings.

## Common agent traps

- Testing internal source imports directly while missing broken `package.json` `exports`, missing built files, or missing `.d.ts` declarations.
- Relying on the library's own unit test suite as **Proof** when packaging, bundling, or public API ergonomics changed.
- Leaving scratch consumer scripts or temp installs behind in the repository.
