# Architecture and Protocol Overview

High-level technical map for developers and evaluators.

Canonical sources:
- [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/ARCHITECTURE.md)
- [PROTOCOL.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/PROTOCOL.md)
- [CLIENT_CONTRACT.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/CLIENT_CONTRACT.md)
Audience: developers, technical evaluators, sponsors
Last verified: 2026-02-19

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

- Full architecture details: [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/ARCHITECTURE.md)
- Wire protocol details: [PROTOCOL.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/PROTOCOL.md)
- Client integration contract: [CLIENT_CONTRACT.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/CLIENT_CONTRACT.md)
- Rules and test mapping: [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md), [TESTPLAN.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/TESTPLAN.md)
