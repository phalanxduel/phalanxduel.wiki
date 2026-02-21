# Play Now

How to try Phalanx: Duel quickly as a player or evaluator.

Canonical sources:
- [HOWTOPLAY.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/HOWTOPLAY.md)
- [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
Audience: players, playtesters, sponsors
Last verified: 2026-02-19

## Quick Start (Hosted)

- Web client: https://play.phalanxduel.com
- Open two browser tabs to run a full two-player session.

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
3. Both players deploy cards until battlefield setup is complete.
4. Alternate attacks through combat and reinforcement.
5. Win by LP depletion, total card depletion, or opponent forfeit.

## What To Expect (Early Phase)

- Core gameplay loop is playable and testable.
- Rough edges still exist; reconnect behavior is still being hardened.
- Design/balance is under active iteration.

## Quick Rules

- Two-player tactical combat on a 2x4 grid per player.
- Damage overflows front row -> back row -> life points.
- Suit bonuses materially affect overflow behavior.

Read full rules: [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)

## If Something Breaks

- Check server health (`/health`)
- Recreate match if server restarted (matches are in-memory)
- File feedback or bug reports: [[Playtest-Feedback-Guide]]
