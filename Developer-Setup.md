# Developer Setup

Reliable first local setup for contributors.

Canonical source:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
Audience: developers
Last verified: 2026-11-26

## Prerequisites

- Node.js `24` (managed via `mise` or exact engine in `package.json`)
- `pnpm` via `corepack enable`
- Optional: Docker (for local observability stack or full verification)

Check:

```bash
node --version
pnpm --version
```

## First-Time Setup

```bash
pnpm install
pnpm test
pnpm typecheck
pnpm lint
```

## Local Development Workflow

The recommended workflow uses the native background service manager:

```bash
rtk pnpm services start all --tmux
```

See [[Run-and-Test-Playbook]] for more operational details.

## Common Setup Problems

- `pnpm: command not found` -> run `corepack enable`, reopen shell
- Node version mismatch -> prefer exact `24.14.0` from `package.json` engines, then rerun install
- Install fails after pulling -> remove `node_modules`, rerun install

## First Contribution Checklist

- Repo installs cleanly
- CI-equivalent checks pass locally
- Server and client dev modes run
- Local create/join gameplay works

Next: [[Contribution-Workflow-Diagram]] -> [[Technical-Tutorial]] -> [[Run-and-Test-Playbook]]
