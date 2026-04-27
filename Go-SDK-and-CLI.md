# Go SDK and CLI Operative

The Phalanx Go SDK provides a high-performance, type-safe interface for building alternative clients, bots, and tactical analysis tools.

## 🚀 Getting Started

The Go SDK is located in the `sdk/go` directory of the main repository.

```bash
go get github.com/phalanxduel/phalanxduel/sdk/go
```

## 🎮 The Duel CLI

We provide a reference CLI implementation that allows you to play Phalanx Duel directly from your terminal.

### Features
- **Deterministic Play**: Full support for all v1.0 tactical phases.
- **Session Re-entry**: Automatic reconnection and state rehydration if your connection drops.
- **Observability**: Built-in logging and tactical briefings.

### Running the CLI
```bash
go run cmd/duel/main.go --match <MATCH_ID> --player <PLAYER_ID>
```

## 🤖 Building Bots

The SDK includes a full WebSocket client that handles:
- **Authentication**: Secure token-based session management.
- **Action Submission**: Type-safe tactical actions (Deploy, Attack, Reinforce, Pass).
- **State Subscription**: Real-time updates via the `TurnViewModel`.

## 📚 Technical Reference
- [Go SDK Source](https://github.com/phalanxduel/phalanxduel/tree/main/sdk/go)
- [OpenAPI Specification](https://github.com/phalanxduel/phalanxduel/blob/main/docs/api/openapi.yaml)
