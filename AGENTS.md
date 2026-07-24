# AGENTS.md

## Cursor Cloud specific instructions

As of this setup, the repository is effectively empty: it contains only `README.md`
(the single line `# cursor`) with no application code, package manifests, lockfiles,
build tooling, tests, or services.

Because of that, there is currently nothing to install, lint, build, test, or run.
The update script is intentionally a guarded no-op that only installs dependencies if a
recognized manifest/lockfile appears later.

Preinstalled toolchain available on the VM (no action needed to obtain these):
- Node.js 22 (`node`, `npm`, `corepack` for `pnpm`/`yarn`)
- Python 3.12 (`python3`, `pip3`)
- Go 1.22, Rust 1.83, Java (OpenJDK 21), Docker

When real product code is added, redo environment discovery and update the update
script (e.g. `npm ci` / `pnpm install` / `pip install -r requirements.txt` / `uv sync`)
plus this file with the actual lint/test/build/run commands for each service.
