# Architecture and Protocol Overview

High-level technical map for developers and evaluators.

Canonical sources:
- [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
- [Schema contract (`shared/src/schema.ts`)](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
- [Server WS handlers (`server/src/app.ts`)](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
Audience: developers, technical evaluators, sponsors
Last verified: 2026-03-09

## Architecture at a Glance

- Server-authoritative game state and action validation
- Deterministic engine for rule application and replayability
- Shared schema layer for typed contracts and JSON schema artifacts
- Web client focused on rendering state and sending intents

## Runtime Flow

1. Client sends intent over WebSocket
2. Server validates action against current state
3. Engine computes next state (or rejects)
4. Server broadcasts filtered state and logs transitions

## Protocol at a Glance

Client -> Server messages:

- `createMatch`
- `joinMatch`
- `action`
- `watchMatch`

Server -> Client messages include:

- `matchCreated`, `matchJoined`, `gameState`
- `actionError`, `matchError`
- `opponentDisconnected`, `opponentReconnected`
- `spectatorJoined`

## Current Caveat

Reconnect by `playerId` is documented as target behavior but not fully wired in
current runtime reconnect flow.

See: [[Known-Limitations]]

## Deep References

- Full architecture details: [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- Site/runtime state flow: [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
- Contract schema source: [`shared/src/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
- Rules and rules/FSM consistency check: [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md), [`verify-doc-fsm-consistency.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/scripts/ci/verify-doc-fsm-consistency.ts)
- Wiki phase graph resource: [[State-Machine-Diagram]]
