# Craft Destroy

Initial Rust library workspace for CrashCraft. No functional components or external dependencies yet.

## Build and publication (Windows)

Requires Rust 1.95 or newer, Cargo, Windows PowerShell and Git.
Extract into the root of the craft-destroy Git repository. Configure origin to https://github.com/iqch/craft-destroy and select a branch. Git credentials and author identity must already be configured.

- `scripts\build\check.cmd`: workspace tests and doctests, no publication.
- `scripts\build\build.cmd`: tests, optimized release build, commit revision files and push to the current branch.
- `powershell -ExecutionPolicy Bypass -File scripts/build/cargo-output.ps1 validate`: tests and release build without Git changes (run from repository root).

Warnings and errors stop publication. No force push or tags. The initial revision includes a minimal link smoke test.

Consumer dependency: `craft-destroy = { git = "https://github.com/iqch/craft-destroy" }`.
