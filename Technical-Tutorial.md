# Technical Tutorial: Build, Play, and Extend Phalanx: Duel

A technical-first walkthrough for contributors, integrators, and developers who
want the canonical implementation details, not just player-facing summaries.

Canonical sources:
- [Repository root](https://github.com/phalanxduel/phalanxduel)
- [Canonical ruleset (`docs/RULES.md`)](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [Architecture (`docs/system/ARCHITECTURE.md`)](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- [Schema contracts (`shared/src/schema.ts`)](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
Audience: technical users, contributors, evaluators
Last verified: 2026-03-08

## 1. Source-of-Truth Map

Use this map when you need to resolve "what is authoritative?"

- Rules authority: [`docs/RULES.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- Runtime phase graph: [`engine/src/state-machine.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/state-machine.ts)
- Turn execution + victory checks: [`engine/src/turns.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)
- Combat algorithm + suit effects: [`engine/src/combat.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/combat.ts)
- Contract authority (actions, messages, game state): [`shared/src/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
- Server transport/runtime orchestration: [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts), [`server/src/match.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match.ts)

## 2. Run It Locally (Your Own Personal Host)

### Development mode (recommended)

```bash
pnpm install
pnpm test
pnpm dev:server
pnpm dev:client
```

Local endpoints:

- Client: `http://localhost:5173`
- Health: `http://localhost:3001/health`
- Swagger UI: `http://localhost:3001/docs`
- OpenAPI JSON: `http://localhost:3001/docs/json`
- WS endpoint: `ws://localhost:3001/ws`

### Container smoke host (optional)

```bash
docker build -t phalanx .
docker run --rm -p 3001:3001 phalanx
```

Reference artifacts:
- [`Dockerfile`](https://github.com/phalanxduel/phalanxduel/blob/main/Dockerfile)
- [`fly.toml`](https://github.com/phalanxduel/phalanxduel/blob/main/fly.toml)

## 3. Play a Full Technical Match

1. Start from `http://localhost:5173`.
2. Choose one flow:
   - PvP: `Create Match` + `Join Match`
   - Solo: `Play vs Bot (Easy)` or `Play vs Bot (Medium)`
   - Spectate: `Watch Match` with a match code
3. Complete deployment (each player fills all 8 board slots).
4. Continue through turn loop until game over.

Runtime phase order:

1. `StartTurn`
2. `AttackPhase`
3. `AttackResolution`
4. `CleanupPhase`
5. `ReinforcementPhase`
6. `DrawPhase`
7. `EndTurn`

Authoritative references:
- [`docs/RULES.md` section 4](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [`engine/src/state-machine.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/state-machine.ts)

## 4. Rules From a Technical Perspective

### Match defaults (Classic v1.0)

- Board: `rows=2`, `columns=4`
- Initial draw: `12`
- Hand size: `4`
- Initiative: `deployFirst=P2`, `attackFirst=P1`
- Pass limits: `maxConsecutivePasses=3`, `maxTotalPassesPerPlayer=5`

Source:
- [`shared/src/schema.ts` `DEFAULT_MATCH_PARAMS`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)

### Attack legality and target model

- Attacker must be in front rank (`rank 0`) of the attacking column.
- Current runtime enforces direct-opposite lane attacks (`defendingColumn === attackingColumn`).

Source:
- [`engine/src/turns.ts` `validateAction` attack branch](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)

### Damage chain and suit boundaries

- Damage path: front card -> back card -> player LP
- Boundary order: `Shield -> Weapon -> Clamp`
- Suit logic: diamonds/club/hearts/spades resolved in deterministic order

Source:
- [`docs/RULES.md` sections 8-9](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [`engine/src/combat.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/combat.ts)

### Special card rules

- Classic Aces and Classic Face Cards are enabled by default.
- Face-card destroy eligibility and ace behavior are implemented in combat resolution.

Source:
- [`docs/RULES.md` sections 10-11](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [`engine/src/combat.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/combat.ts)

### Win conditions

- LP depletion
- Card depletion
- Forfeit
- Pass-limit

Source:
- [`engine/src/turns.ts` `checkVictory`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)

## 5. API and Protocol Surfaces

### HTTP

- `GET /health` -> operational health and observability flags
- `GET /api/defaults` -> default match params + constraints
- `POST /matches` -> create pending match id
- `GET /matches` -> active match feed

Source:
- [`server/src/app.ts` route registration](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)

### WebSocket message contract

Client messages include:

- `createMatch`
- `joinMatch`
- `watchMatch`
- `action`

Server messages include:

- `matchCreated`, `matchJoined`, `gameState`
- `spectatorJoined`
- `actionError`, `matchError`
- `opponentDisconnected`, `opponentReconnected`

Source:
- [`shared/src/schema.ts` `ClientMessageSchema` and `ServerMessageSchema`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
- [`server/src/app.ts` WS switch](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)

### API docs

- Swagger/OpenAPI: run server locally and open `/docs`
- Generated API reference (typedoc): [`docs/api/index.html`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/api/index.html)

## 6. How to Extend the Platform

### A) Change rule behavior safely

1. Update canonical rule text in `docs/RULES.md`.
2. Update engine runtime (`turns.ts`, `combat.ts`, `state-machine.ts`) as needed.
3. Update architecture doc if phase/transition semantics changed.
4. Add or adjust tests in `engine/tests`.
5. Run:

```bash
pnpm rules:check
pnpm test:engine
pnpm test
```

Guardrail:
- [`scripts/ci/verify-doc-fsm-consistency.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/scripts/ci/verify-doc-fsm-consistency.ts)

### B) Add or modify an action type

When you add an action, touch all four layers:

1. Contract: `shared/src/schema.ts` (`ActionSchema`, message schemas)
2. Engine: `validateAction` + `applyAction` in `engine/src/turns.ts`
3. Server: WS action path in `server/src/app.ts` and orchestration in `server/src/match.ts`
4. Client: intent dispatch and UI affordances

### C) Hook into action processing

Current extension seams:

- Telemetry wrapper around action execution:
  - [`server/src/telemetry.ts` `GameTelemetry.recordAction`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/telemetry.ts)
- Transaction-log/state-hash emission:
  - [`engine/src/turns.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)
- Structured `game_action` log events:
  - [`server/src/app.ts` action handler](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)

## 7. Contribute Quickly

Start sequence:

1. [[Developer-Setup]]
2. [[Run-and-Test-Playbook]]
3. [[Contributing-and-PR-Process]]

Core gates before PR:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm schema:check
pnpm rules:check
```

## 8. Companion Pages

For player-style walkthrough language, see site pages:

- [Official tutorial](https://phalanxduel.com/tutorial/)
- [How to Play](https://phalanxduel.com/how-to-play/)
- [Rules Summary](https://phalanxduel.com/rules/)
- [Battle Calculator](https://phalanxduel.com/battle-calculator/)
- [Battle Calculator Tests](https://phalanxduel.com/battle-calculator-tests/)

## 9. Website Homepage + Battle Calculator Internals

If you are updating the website surface itself, these are the key files in the
site repository:

- Homepage entry: [`index.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/index.md)
- Homepage content/variant data: [`_data/homepage.yml`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/_data/homepage.yml)
- Homepage section router: [`_includes/home/render-section.html`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/_includes/home/render-section.html)
- Battle calculator page: [`battle-calculator.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/battle-calculator.md)
- Battle calculator test runner page: [`battle-calculator-tests.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/battle-calculator-tests.md)
- Shared battle resolver: [`assets/js/battle-resolver.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-resolver.js)
- Calculator UI wiring: [`assets/js/battle-calculator.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-calculator.js)
- QUnit scenarios: [`assets/js/battle-calculator.qunit.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-calculator.qunit.js)
- Conditional script loading: [`_layouts/default.html`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/_layouts/default.html)

Battle calculator modes:

- `canonical_v1_0` (default): primary educational mode
- `legacy_reference`: historical comparison mode
- `intro_rules`: compatibility alias routed to canonical

Practical workflow:

1. Adjust copy and mode explanations in `battle-calculator.md`.
2. Adjust resolver behavior in `assets/js/battle-resolver.js`.
3. Add/adjust assertions in `assets/js/battle-calculator.qunit.js`.
4. Verify in browser at `/battle-calculator-tests/`.

For competitive correctness, treat `game/docs/RULES.md` and the `engine/`
implementation as final authority; use the website calculator as an educational
and comparison tool.
