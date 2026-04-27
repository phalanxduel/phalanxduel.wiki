# Go SDK and CLI Operative

The Phalanx Go SDK provides a high-performance, type-safe interface for building alternative clients, bots, and tactical analysis tools.

## 🚀 Getting Started

The Go SDK is located in the `sdk/go` directory of the main repository.

```bash
go get github.com/phalanxduel/phalanxduel/sdk/go
```

## 🎮 The Duel CLI

The official terminal client is located in `clients/go/duel-cli`.

### Features
- **Deterministic Play**: Full support for all v1.0 tactical phases.
- **Session Re-entry**: Automatic reconnection and state rehydration if your connection drops.
- **Observability**: Native OpenTelemetry (OTel) integration for live tactical traces.
- **Cross-Platform**: Compiled binaries for Linux, macOS, and Windows.

### Running the CLI
```bash
# Build from source
go build -o phx ./clients/go/duel-cli

# Connect to a match
./phx --server https://api.phalanxduel.com --match <MATCH_ID>
```

## 🤖 Building Bots

The SDK includes a full WebSocket client that handles:
- **Authentication**: Secure token-based session management.
- **Action Submission**: Type-safe tactical actions (Deploy, Attack, Reinforce, Pass).
- **State Subscription**: Real-time updates via the `TurnViewModel`.

## 📚 Technical Reference
- [Go SDK Source](https://github.com/phalanxduel/phalanxduel/tree/main/sdk/go)
- [OpenAPI Specification](https://github.com/phalanxduel/phalanxduel/blob/main/docs/api/openapi.yaml)
