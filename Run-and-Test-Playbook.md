# Run and Test Playbook

Fast operational loop for contributors.

For a single end-to-end technical walkthrough (rules + APIs + extension points),
see [[Technical-Tutorial]].

Canonical sources:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [Canonical rules](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- [Briefing (site)](https://phalanxduel.com/learn/getting-started/)
- [CONTRIBUTING.md](https://github.com/phalanxduel/phalanxduel/blob/main/CONTRIBUTING.md)
Audience: contributors and playtest facilitators
Last verified: 2026-04-27

## Daily Dev Loop

The recommended workflow uses the native background service manager (managed via `bin/services`) to orchestrate all development processes. The `pnpm services` script provides a convenient alias for this tool:

```bash
rtk pnpm services start all --tmux  # Starts all services (server, client, admin) in tmux
# OR
rtk pnpm services start all -d      # Starts them as detached background daemons
```

Monitor and manage:
```bash
rtk pnpm services status            # Check running services
rtk pnpm services logs server       # Tail server logs
rtk pnpm services stop all          # Gracefully spin down
```

Defaults:

- Server: `http://localhost:3001`
- Client: `http://localhost:5173`
- Admin: `http://localhost:5174`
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

## Website Tutorial / Calculator Validation (if you touched `../site`)

```bash
cd ../site
./bin/pipeline test
./bin/qunit_playwright.sh
```

## Manual Gameplay QA

- Use two browser tabs
- Tab 1 creates match
- Tab 2 joins match via match ID
- Play through full deployment (all 8 slots each), combat, reinforcement, and game end
- Verify spectator watch path with `?watch=<matchId>` or lobby watch input
- Verify bot path with `Play vs Bot (Easy/Medium)`

Optional helper:

```bash
./bin/phalanx-qa.zsh
```

## Rule Change Loop (TDD-first)

1. Update the rule and stable evidence ID in `docs/gameplay/rules.md`
2. Update `docs/system/ARCHITECTURE.md` and `engine/src/state-machine.ts` if phase/transition behavior changed
3. Write failing test first
4. Implement minimal code
5. Run full quality gates

## Known Dev Caveat

Reconnect reattachment by `playerId` is not fully wired in current server
runtime path. Rejoin attempts can return `MATCH_FULL` in an already-full match.

Reference: [[Known-Limitations]]
