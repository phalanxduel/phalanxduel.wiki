# Known Limitations

Current limitations that matter to players, contributors, and evaluators in the v1.4.0 production release.

Canonical sources:
- [Backlog tasks](https://github.com/phalanxduel/phalanxduel/tree/main/backlog/tasks)
- [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
- [Schema contract (`shared/src/schema.ts`)](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)

Audience: players, playtesters, developers, sponsors
Last verified: 2026-11-26

## 🛡️ Transition to Stability

With v1.4.0, reconnect, persistence, deterministic replay, combat explanation, and declared-domain combat verification are production validated. Remaining limits concern scope, ecosystem breadth, and evidence that cannot honestly be treated as a universal proof.

## 1. Ecosystem Constraints

- **SDK Scope**: Go and TypeScript are the maintained generated SDK surfaces. Other languages require independent compatibility work.
- **Client Diversity**: The browser is the primary visual client. Native mobile wrappers remain experimental.

## 2. Platform Constraints

- **Proof Boundary**: Exhaustive combat evidence covers the declared two-rank competitive domain, not every custom Hybrid/Manual geometry.
- **Balance**: Deterministic MCTS and benchmark tooling improve experiments but do not prove strategy optimality or population-wide balance.

## 3. Operations

- **Single Release Environment**: Staging is retired. Release confidence comes from local/CI gates, the immutable image, and direct production health/readiness/version evidence.
- **Operational Evidence**: OTel and production health demonstrate runtime behavior; they do not replace gameplay proofs or statistical balance studies.

## Visibility and Tracking

- High-level roadmap: [[Roadmap-Now-Next-Later]]
- Production release updates: [[Production-Release-Updates]]
- Production-validated closures: [[Resolved-Limitations]]
- Runtime context diagram: [[Runtime-Sequence-Diagram]]
- Match lifecycle context: [[Match-Lifecycle-Diagram]]
- Detailed tasks and status: [Backlog tasks](https://github.com/phalanxduel/phalanxduel/tree/main/backlog/tasks)
