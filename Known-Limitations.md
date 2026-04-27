# Known Limitations

Current limitations that matter to players, contributors, and evaluators in the v1.0.0 Stable release.

Canonical sources:
- [TODO.md](https://github.com/phalanxduel/phalanxduel/blob/main/TODO.md)
- [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
- [Schema contract (`shared/src/schema.ts`)](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)

Audience: players, playtesters, developers, sponsors
Last verified: 2026-04-27

## 🛡️ Transition to Stability

With the release of v1.0.0, the most critical protocol gaps (reconnect, persistence, and determinism) have been resolved. The remaining limitations are focused on ecosystem expansion and secondary UX polish.

## 1. Ecosystem Constraints

- **SDK Parity**: While the Go SDK is high-fidelity, the Swift and Python SDKs are currently in a "contribution-needed" state and may not support the latest rehydration semantics.
- **Client Diversity**: The primary client is the web browser. Native mobile wrappers (SwiftUI/Android) are experimental.

## 2. Platform Constraints

- **Regional Latency**: Current deployments are focused on North America and Europe. High-latency matches (>200ms) may experience slight UI jitter during rapid cascade resolutions.
- **Bot Intelligence**: The Medium-difficulty bot uses a deterministic heuristic. Advanced strategic depth (ML-based) is currently on the long-term roadmap.

## 3. Operations

- **Telemetry Verbosity**: In high-load scenarios, OTel spans may be sampled to preserve collector throughput. Detailed per-turn traces are guaranteed for ranked matches only.

## Visibility and Tracking

- High-level roadmap: [[Roadmap-Now-Next-Later]]
- Production release updates: [[Production-Release-Updates]]
- Production-validated closures: [[Resolved-Limitations]]
- Runtime context diagram: [[Runtime-Sequence-Diagram]]
- Match lifecycle context: [[Match-Lifecycle-Diagram]]
- Detailed tasks and status: [TODO.md](https://github.com/phalanxduel/phalanxduel/blob/main/TODO.md)
