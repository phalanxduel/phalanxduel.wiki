# Run and Test Playbook

Fast operational loop for contributors.

Canonical sources:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [HOWTOPLAY.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/HOWTOPLAY.md)
- [CONTRIBUTING.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/CONTRIBUTING.md)
Audience: contributors and playtest facilitators
Last verified: 2026-02-19

## Daily Dev Loop

```bash
pnpm dev:server
pnpm dev:client
```

Defaults:

- Server: `http://localhost:3001`
- Client: `http://localhost:5173`
- WS path: same-origin `/ws` from client with Vite proxy to server in dev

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

## Manual Gameplay QA

- Use two browser tabs
- Tab 1 creates match
- Tab 2 joins match via match ID
- Play through deployment, combat, reinforcement, and game end

Optional helper:

```bash
./bin/phalanx-qa.zsh
```

## Rule Change Loop (TDD-first)

1. Update rule in `docs/RULES.md`
2. Update mapping in `docs/TESTPLAN.md`
3. Write failing test first
4. Implement minimal code
5. Run full quality gates

## Known Dev Caveat

Reconnect reattachment by `playerId` is not fully wired in current server
runtime path. Rejoin attempts can return `MATCH_FULL` in an already-full match.

Reference: [[Known-Limitations]]
