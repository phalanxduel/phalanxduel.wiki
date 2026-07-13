# Technical Tutorial: Run, Verify, and Extend Phalanx: Duel

Technical-first walkthrough for contributors and advanced users who want
authoritative behavior from source, not just player-facing summaries.

Canonical sources:
- [Game repository (`phalanxduel/phalanxduel`)](https://github.com/phalanxduel/phalanxduel)
- [Site repository (`phalanxduel/phalanxduel.github.io`)](https://github.com/phalanxduel/phalanxduel.github.io)
- [Canonical ruleset](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- [Schema contracts (`shared/src/schema.ts`)](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
- [Official site tutorial source (`tutorial.md`)](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/tutorial.md)
- [Battle calculator source (`battle-calculator.md`)](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/battle-calculator.md)
Audience: contributors, integrators, technical evaluators
Last verified: 2026-07-13

## 1. Recent Update Snapshot (2026-07-13)

Phalanx Duel v1.4.0 is live in production. Key additions:

- **Corrected Combat Semantics**: new matches default to rules spec v3.0 while replay dispatch preserves historical behavior.
- **Authoritative Combat Mathematics**: verified arithmetic provenance drives preview, narration, event details, replay, and post-match proof.
- **Scientific Assurance**: independent combat checking, liveness properties, replay equivalence, mutation resistance, and observer noninterference.
- **Presentation Choreography**: deterministic ownership for narration, phase, combat effects, and terminal transitions.
- **Advanced Bots**: deterministic MCTS strategy and bot-battle benchmarking.

### Visual Assets
- [Lobby Quickstart Video](https://github.com/phalanxduel/phalanxduel/blob/main/client/public/tutorials/lobby_quickstart.webm)
- [Deployment Basics Video](https://github.com/phalanxduel/phalanxduel/blob/main/client/public/tutorials/deployment_basics.webm)
- [Combat Cascade Video](https://github.com/phalanxduel/phalanxduel/blob/main/client/public/tutorials/combat_cascade.webm)
- [Artifacts Gallery](https://github.com/phalanxduel/phalanxduel/tree/main/artifacts/gallery) (Screenshots of gameplay phases)

## 2. Source-of-Truth Map

Use this map when game behavior and website wording appear to differ.

- Rules authority: [`docs/gameplay/rules.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- Assurance vocabulary: [`docs/reference/gameplay-assurance.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/reference/gameplay-assurance.md)
- Runtime phase graph: [`engine/src/state-machine.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/state-machine.ts)
- Wiki-rendered state diagram: [[State-Machine-Diagram]]
- Diagram hub: [[Diagram-Index]]
- Turn execution + victory checks: [`engine/src/turns.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)
- Combat algorithm: [`engine/src/combat.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/combat.ts)
- Message and state contracts: [`shared/src/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
- Site tutorial content: [`tutorial.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/tutorial.md)
- Homepage active variant + progression content: [`_data/homepage.yml`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/_data/homepage.yml)
- Battle calculator runtime: [`assets/js/battle-resolver.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-resolver.js)
- Battle calculator tests: [`assets/js/battle-calculator.qunit.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-calculator.qunit.js)
- API topology diagram: [[API-Surface-Diagram]]
- Database ERD: [[Database-ERD]]

## 3. Run Both Repos Locally

### Game runtime (authoritative engine/server)

Prerequisite: Node.js `24` and `pnpm`.

```bash
cd ../game
pnpm install
pnpm dev:server
pnpm dev:client
```

Run the server and client in separate host-native terminals. Database commands and server-starting tooling must use the repository's environment-isolation wrappers.

Local endpoints:
- Client: `http://localhost:5173`
- Server (API): `http://localhost:3001`
- Admin: `http://localhost:5174`
- Health: `http://localhost:3001/health`
- Swagger UI: `http://localhost:3001/docs`
- OpenAPI JSON: `http://localhost:3001/docs/json`
- WebSocket: `ws://localhost:3001/ws`

### Site runtime (docs/tutorial/calculator)

```bash
cd ../site
bin/dev
```

Local endpoint:
- Site preview: `http://127.0.0.1:4000`

## 4. Technical Playthrough Path

Use this sequence to understand behavior quickly, then verify against source:

1. Read [Tactical Briefing](https://phalanxduel.com/learn/getting-started/) for phase flow and board model.
2. Open [Battle Calculator](https://phalanxduel.com/tools/battle-calculator/) and test one column interaction.
3. Confirm result shape with [Battle Calculator Tests](https://phalanxduel.com/battle-calculator-tests/).
4. Reproduce the same interaction in the local game client (`localhost:5173`).
5. Resolve any mismatch by checking `docs/gameplay/rules.md`, `engine/src/combat-math.ts`, and `engine/src/combat.ts`.

Homepage progression context now lives in the site data model:
- [`_data/homepage.yml` active variant `expectations_conversion_v1`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/_data/homepage.yml)
- Includes explicit `Curious -> Player -> Master` and Battle Calculator callouts.

## 5. Rules From a Technical Perspective

### Match defaults (game v1.4.0 / rules spec v3.0)

- Board: `rows=2`, `columns=4`
- Initial draw: `12`
- Hand size: `4`
- Initiative: `deployFirst=P2`, `attackFirst=P1`
- Pass limits: `maxConsecutivePasses=3`, `maxTotalPassesPerPlayer=5`

Source:
- [`shared/src/schema.ts` `DEFAULT_MATCH_PARAMS`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)

### Deterministic phase lifecycle

1. `StartTurn`
2. `DeploymentPhase` (optional)
3. `AttackPhase`
4. `AttackResolution`
5. `CleanupPhase`
6. `ReinforcementPhase`
7. `DrawPhase`
8. `EndTurn`

Source:
- [`docs/gameplay/rules.md` section 4](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- [`engine/src/state-machine.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/state-machine.ts)

### Attack legality

- Attacker must exist in front rank (`rank 0`) of attacking column.
- Runtime currently requires direct-opposite lane targeting (`defendingColumn === attackingColumn`).

Source:
- [`engine/src/turns.ts` `validateAction`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)

### Boundary semantics and suits

- Damage path: front card -> back card -> player LP
- Canonical boundary order: `Shield -> Weapon -> Clamp`
- Aces + face-card destroy eligibility are mode-gated and implemented in combat logic

Source:
- [`docs/gameplay/rules.md` sections 8-12](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- [[Gameplay-Assurance-and-Combat-Mathematics]]
- [`engine/src/combat.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/combat.ts)

### Victory checks

- LP depletion
- Card depletion
- Forfeit
- Pass-limit

Source:
- [`engine/src/turns.ts` `checkVictory`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)

## 6. API and Protocol Surfaces

### Core HTTP

- `GET /health`
- `GET /api/defaults`
- `POST /matches`
- `GET /matches`
- `GET /matches/:matchId/replay` (basic-auth protected replay validation)

Source:
- [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- Diagram: [[API-Surface-Diagram]]

### Auth + profile endpoints

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `POST /api/auth/gamertag`
- `POST /api/auth/profile`

Source:
- [`server/src/routes/auth.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/auth.ts)

### Ladder endpoints (recent game platform addition)

- `GET /api/ladder/:category`
- `GET /api/ladder/:category/:userId`
- `GET /api/stats/:userId/history`

Source:
- [`server/src/routes/ladder.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/ladder.ts)
- [`server/src/ladder.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/ladder.ts)
- Data model: [[Database-ERD]]

### WebSocket message contract

Client messages include:
- `createMatch`
- `joinMatch`
- `watchMatch`
- `action`
- `authenticate`

Server messages include:
- `matchCreated`, `matchJoined`, `gameState`, `spectatorJoined`
- `actionError`, `matchError`
- `opponentDisconnected`, `opponentReconnected`
- `authenticated`, `auth_error`

Source:
- [`shared/src/schema.ts` (`ClientMessageSchema`, `ServerMessageSchema`)](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
- [`server/src/app.ts` WebSocket switch](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)

## 7. Website Tutorial + Battle Calculator Internals

Key site files:
- Tutorial page: [`tutorial.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/tutorial.md)
- Homepage entrypoint: [`index.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/index.md)
- Homepage variants/data: [`_data/homepage.yml`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/_data/homepage.yml)
- Calculator page: [`battle-calculator.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/battle-calculator.md)
- Calculator test page: [`battle-calculator-tests.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/battle-calculator-tests.md)
- Resolver logic: [`assets/js/battle-resolver.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-resolver.js)
- UI wiring: [`assets/js/battle-calculator.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-calculator.js)
- QUnit suite: [`assets/js/battle-calculator.qunit.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-calculator.qunit.js)
- Conditional script loader: [`_layouts/default.html`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/_layouts/default.html)

Calculator modes:
- `current_v3_0` (default; game v1.4.0)
- `legacy_reference` (historical prototype comparison)
- `intro_rules` (compatibility alias to canonical)

Practical update workflow:

1. Update copy/UX notes in `battle-calculator.md`.
2. Update resolution behavior in `assets/js/battle-resolver.js`.
3. Update assertions in `assets/js/battle-calculator.qunit.js`.
4. Validate in browser at `/battle-calculator-tests/`.

Site test commands:

```bash
cd ../site
./bin/pipeline test
./bin/qunit_playwright.sh
```

## 8. Extend the Platform Safely

### A) Change rule behavior

1. Update `docs/gameplay/rules.md`.
2. Update engine (`turns.ts`, `combat.ts`, `state-machine.ts`).
3. Update architecture docs if transition semantics changed.
4. Update tests in `engine/tests`.
5. If player-facing tutorial/calculator text depends on the rule, update site pages and QUnit cases.

Required checks:

```bash
cd ../game
pnpm rules:check
pnpm test:engine
pnpm test
```

Guardrail:
- [`scripts/ci/verify-doc-fsm-consistency.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/scripts/ci/verify-doc-fsm-consistency.ts)

### B) Add or modify an action type

Touch these layers:

1. Contract: `shared/src/schema.ts` (`ActionSchema`, message schemas)
2. Engine: `validateAction` and `applyAction` in `engine/src/turns.ts`
3. Server: WS handling in `server/src/app.ts` and orchestration in `server/src/match.ts`
4. Client: intent dispatch + UI affordances

### C) Hook into action processing

Extension seams:
- Telemetry wrapper: [`server/src/telemetry.ts` (`GameTelemetry.recordAction`)](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/telemetry.ts)
- Transaction log + state hash emissions: [`engine/src/turns.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)
- Structured action logging at WS boundary: [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)

## 9. Contribute Quickly

Start sequence:

1. [[Developer-Setup]]
2. [[Run-and-Test-Playbook]]
3. [[Contributing-and-PR-Process]]

Core game gates before PR:

```bash
cd ../game
pnpm lint
pnpm typecheck
pnpm test
pnpm schema:check
pnpm rules:check
```

Site gates for tutorial/calculator/homepage changes:

```bash
cd ../site
./bin/pipeline test
```

Rule adjudication authority:
- Use `../game/docs/gameplay/rules.md` and `../game/engine/src/*` as final authority.
- Treat site tutorial/calculator as player and validation surfaces that must track canonical behavior.
