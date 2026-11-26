# Go SDK and CLI Operative

The Phalanx Go CLI (`duel-cli`) and generated Go SDK provide a fast, type-safe interface for playing cross-platform matches against browser players and bots over the canonical REST and WebSocket protocol.

## Installing `duel-cli` (v1.6.0)

Install a prebuilt or source-compiled binary without cloning the monorepo:

```bash
# Homebrew (macOS)
brew tap phalanxduel/tap
brew trust phalanxduel/tap
brew install duel-cli

# go install (any platform with Go 1.24+)
go install github.com/phalanxduel/phalanxduel/clients/go/duel-cli@latest
```

## Running the CLI

```bash
# Interactive menu (Create duel, Join duel, Bot Random / Heuristic / MCTS Expert)
PHALANX_SERVER_URL=https://play.phalanxduel.com duel-cli

# Jump straight into a browser match or LAN tournament table
PHALANX_SERVER_URL=http://10.36.1.149:3001 duel-cli -name Alice -join <MATCH_ID_OR_INVITE_URL>

# Autonomous random play for smoke tests
PHALANX_SERVER_URL=http://127.0.0.1:3001 duel-cli -auto
```

### Supported Flags & Modes
- `-name <gamertag>` — Player display name (skips interactive name prompt)
- `-join <uuid-or-url>` — Join an existing match directly via match UUID or `?action=join&match=<uuid>` invite URL
- `-auto` — Automatically choose valid moves until the match completes
- **Bot opponents**: `bot-random` (Easy), `bot-heuristic` (Medium), and `bot-mcts` (Expert MCTS)
- **Reliable transport**: Implements ACK tracking, reconnect, pending replay, and wire-format compatibility checks (`schemaVersion` via `GET /api/defaults`)

## Building from Source & Generating the Go SDK

`sdk/go` is generated locally by `pnpm sdk:gen` (`scripts/gen-sdk.ts`) and synced into `clients/go/duel-cli/internal/phalanxapi`:

```bash
cd clients/go/duel-cli
go test ./...
go run .
```

From the repo root, verify formatting, tests, and compilation with `pnpm go:clients:check`.

## Technical Reference
- [Go CLI Source & README](https://github.com/phalanxduel/phalanxduel/tree/main/clients/go/duel-cli)
- [OpenAPI Specification (`openapi.json`)](https://github.com/phalanxduel/phalanxduel/blob/main/docs/api/openapi.json)
- [AsyncAPI WebSocket Specification (`asyncapi.yaml`)](https://github.com/phalanxduel/phalanxduel/blob/main/docs/api/asyncapi.yaml)
- [Cross-Platform Tutorial (`ep-19`)](https://phalanxduel.com/learn/tutorials/#season-5)
