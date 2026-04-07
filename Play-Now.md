# Play Now

How to try Phalanx: Duel quickly as a player or evaluator.

Canonical sources:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [Tactical Briefing (site)](https://phalanxduel.com/learn/getting-started/)
- [Briefing (site)](https://phalanxduel.com/learn/getting-started/)
- [Quick Reference (site)](https://phalanxduel.com/quick-reference/)
Audience: players, playtesters, sponsors
Last verified: 2026-03-09

## Quick Start (Hosted)

- Web client: https://play.phalanxduel.com
- Choose one of the live entry paths:
  - `Create Match` + `Join Match` for PvP
  - `Play vs Bot (Easy)` or `Play vs Bot (Medium)` for solo practice
  - `Watch Match` to spectate with a match code

## Quick Start (Local)

```bash
pnpm install
pnpm dev:server
pnpm dev:client
```

Then open `http://localhost:5173` in two tabs.

## 2-Minute How-To

1. Player 1 enters a name and clicks Create Match.
2. Player 2 enters a name, pastes Match ID, and joins.
3. Both players deploy until each board has all 8 battlefield slots filled.
4. Combat begins and follows the 7-phase deterministic turn loop.
5. Win by LP depletion, total card depletion, forfeit, or pass-limit.

Optional warm-up path:
- Run through the [Tactical Briefing](https://phalanxduel.com/learn/getting-started/) once.
- Use the [Battle Calculator](https://phalanxduel.com/tools/battle-calculator/) in `Canonical v1.0` mode for suit/boundary spot checks.

## What To Expect (Early Phase)

- Core gameplay loop is playable and testable.
- Rough edges still exist; reconnect behavior is still being hardened.
- Design/balance is under active iteration.

## Quick Rules

- Two-player tactical combat on a 2x4 grid per player.
- Attacks come from front rank (rank 0) and currently target the directly opposing column.
- Damage overflows front -> back -> life points.
- Suit boundaries resolve in canonical order: Shield -> Weapon -> Clamp.
- Pass-limit loss is active at 3 consecutive or 5 total passes by one player.

Read full rules: [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)

Player context:
- [Tactical Briefing](https://phalanxduel.com/learn/getting-started/)
- [Briefing](https://phalanxduel.com/learn/getting-started/)
- [Rules v1.0 Summary](https://phalanxduel.com/learn/rules/)
- [Quick Reference](https://phalanxduel.com/quick-reference/)
- [Battle Calculator](https://phalanxduel.com/tools/battle-calculator/)
- [Battle Calculator Tests](https://phalanxduel.com/battle-calculator-tests/)
- Technical wiki path: [[Technical-Tutorial]]

## If Something Breaks

- Check server health (`/health`)
- Recreate match if server restarted (matches are in-memory)
- File feedback or bug reports: [[Playtest-Feedback-Guide]]
