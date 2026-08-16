# scratch

## Cursor Cloud specific instructions

This repository is currently an empty **scratch / starter** repo. As of this
writing it contains only `README.md` and this `AGENTS.md` — there is **no
application code, package manifest, lockfile, test suite, build system, or
runnable service** yet. There is therefore nothing to install, lint, test,
build, or run until code is added.

### Available base toolchains

The Cloud Agent base image already provides working toolchains (no install
step needed to use them):

- Node.js 22 with `npm`, `pnpm`, and `yarn`
- Python 3.12 with `pip`
- Go 1.22
- Rust / `cargo`
- `git`

### Update script behavior

The configured startup update script is intentionally minimal and **guarded**:
it installs dependencies only if a recognized manifest appears, so it is a
no-op in the current empty state.

- Node: runs `pnpm install` / `yarn install` / `npm ci` / `npm install` based
  on which lockfile/`package.json` is present.
- Python: runs `pip3 install -r requirements.txt` if that file is present.

### When you add a real project here

Once actual code is added, update this section (and the startup update script
via the environment setup tooling) to describe how to lint, test, build, and
run each service. Prefer the project's own package-manager scripts
(`package.json` scripts, `Makefile`, etc.) rather than duplicating commands.
