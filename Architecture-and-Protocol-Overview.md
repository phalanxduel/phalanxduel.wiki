# Architecture and Protocol Overview

High-level technical map for developers and evaluators.

Canonical sources:
- [FULL_STACK.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/architecture/FULL_STACK.md)
- [Architecture Principles](https://github.com/phalanxduel/phalanxduel/blob/main/docs/architecture/principles.md)
- [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/architecture/site-flow.md)
- [Schema contract (`shared/src/schema.ts`)](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
- [Server WS handlers (`server/src/app.ts`)](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
Audience: developers, technical evaluators, sponsors
Last verified: 2026-09-07

## Start With Diagrams

- System context: [[System-Context-Diagram]]
- Container architecture: [[Container-Architecture-Diagram]]
- Runtime sequence: [[Runtime-Sequence-Diagram]]
- Phase graph: [[State-Machine-Diagram]]
- Match lifecycle: [[Match-Lifecycle-Diagram]]
- API map: [[API-Surface-Diagram]]
- Persistence map: [[Database-ERD]]
- Diagram hub: [[Diagram-Index]]

## Architecture at a Glance

- Server-authoritative game state and action validation
- Deterministic engine for rule application and replayability
- Shared schema contracts for WS and game payloads
- Web client focused on rendering state and sending intents

## North Star Status Labels (Owner: Mike)

- `stable`: deterministic core loop, canonical rules/spec mapping, WS contracts, persisted-identity reconnect, ledger recovery, replay integrity, and calculation provenance
- `experimental`: native clients, custom geometries, tournament formats, and population-wide balance claims

## Runtime Flow

1. Client sends intent over WebSocket
2. Server validates action against current state
3. Engine computes next state (or rejects)
4. Server verifies and records transition context, arithmetic provenance, replay evidence, and telemetry
5. Server broadcasts observer-safe projections to players and delayed spectators

## Protocol at a Glance

Client -> Server messages:

- `createMatch`
- `joinMatch`
- `watchMatch`
- `action`
- `authenticate`

Server -> Client messages include:

- `matchCreated`, `matchJoined`, `gameState`, `spectatorJoined`
- `actionError`, `matchError`
- `opponentDisconnected`, `opponentReconnected`
- `authenticated`, `auth_error`

## Current Caveat

Raw `GameState` is internal authority. Clients, competitive bots, and spectators consume role-specific projections; custom clients must not assume access to hidden state.

See: [[Known-Limitations]]

## Deep References

- Full architecture details: [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- Site/runtime state flow: [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
- Contract schema source: [`shared/src/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
- Rules and evidence checks: [gameplay/rules.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md), [Gameplay Assurance Charter](https://github.com/phalanxduel/phalanxduel/blob/main/docs/reference/gameplay-assurance.md)
- API-first technical guide: [[Technical-Tutorial]]
