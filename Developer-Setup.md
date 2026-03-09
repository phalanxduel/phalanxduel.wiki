# Developer Setup

Reliable first local setup for contributors.

Canonical source:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
Audience: developers
Last verified: 2026-03-09

## Prerequisites

- Node.js `24.14.0` (engine pinned in `package.json`)
- `pnpm` via `corepack enable`
- Optional: Docker (for local observability stack)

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

If those pass, your environment is ready.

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
