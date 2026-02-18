# Developer Setup

Use this page for a reliable first local setup. Canonical command references
remain in `phalanx/README.md`.

## Prerequisites

- Node.js `>= 20`
- `pnpm` (via `corepack enable`)
- Optional: Docker (only for local observability stack)

Check:

```bash
node --version
pnpm --version
```

## First-Time Setup

```bash
cd ~/github.com/just3ws/phalanx
pnpm install
pnpm test
pnpm typecheck
pnpm lint
```

If those pass, your environment is ready.

## Common Setup Problems

- `pnpm: command not found`

Run `corepack enable` and reopen shell.

- Node version mismatch

Install/switch Node to `>=20`, then rerun `pnpm install`.

- Dependency install fails after pulling

Delete `node_modules` and rerun `pnpm install`.

## First Contribution Checklist

- Repo installs cleanly.
- All CI-equivalent checks pass locally.
- You can run both server and client dev modes.
- You can create and join a match locally.

Next: [[Run-and-Test-Playbook]]
