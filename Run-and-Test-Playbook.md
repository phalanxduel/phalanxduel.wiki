# Run and Test Playbook

This page is the fast operational loop for contributors.

## Daily Dev Loop

```bash
cd ~/github.com/just3ws/phalanx
pnpm dev:server
pnpm dev:client
```

- Server default: `http://localhost:3001`
- Client default: `http://localhost:5173`

Health check:

```bash
curl http://localhost:3001/health
```

## Core Quality Gates (must pass before PR)

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm schema:check
pnpm rules:check
```

## End-to-End Manual Gameplay QA

Use two browser tabs:

- Tab 1 creates match
- Tab 2 joins match via match ID

Play through deployment, combat, reinforcement, and game end.

Automation helper:

```bash
./bin/phalanx-qa.zsh
```

## Rule Change Loop (TDD-first)

1. Update rule in `docs/RULES.md`.
1. Add/adjust mapping in `docs/TESTPLAN.md`.
1. Write failing test first.
1. Implement minimum code.
1. Run full gates.

## Quick Troubleshooting

- Reconnect/blank client: verify server is running first.
- Match not found: server restart clears in-memory matches.
- Port conflict: set `PORT=...` for server and keep client WS config aligned.

Canonical detailed references:

- `phalanx/docs/HOWTOPLAY.md`
- `phalanx/docs/CONTRIBUTING.md`
