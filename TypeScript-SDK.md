# TypeScript SDK

The TypeScript SDK is the authoritative reference for building web-based clients and Node.js tactical operatives.

## 📦 Installation

The TS SDK is published as an internal workspace package and is also available for external consumption.

```bash
npm install @phalanxduel/sdk
```

## 🛠️ Core Capabilities

### 1. WebSocket Client
The SDK provides a robust `PhalanxClient` that manages the complex lifecycle of a tactical match:
- **Auto-Reconnect**: Resilient socket management with exponential backoff.
- **State Rehydration**: Automatically fetches the latest match ledger on connection.
- **Action Validation**: Local pre-flight checks to ensure actions are valid before submission.

### 2. Type-Safe Models
Full TypeScript definitions for the entire Phalanx domain:
- `BattlefieldCard`
- `TurnViewModel`
- `MatchAction`
- `CascadeResult`

## 🧪 Usage Example

```typescript
import { PhalanxClient } from '@phalanxduel/sdk';

const client = new PhalanxClient('https://api.phalanxduel.com');
await client.connect(matchId, playerId);

client.on('turnUpdate', (view) => {
  console.log('Current Phase:', view.phase);
});
```

## 📚 Resources
- [TS SDK Source](https://github.com/phalanxduel/phalanxduel/tree/main/sdk/ts)
- [Client Implementation Reference](https://github.com/phalanxduel/phalanxduel/blob/main/client/src/game.tsx)
