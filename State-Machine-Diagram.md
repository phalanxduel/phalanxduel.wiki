# State Machine Diagram

Mermaid state diagram for the canonical Phalanx Duel phase machine.

Canonical source:
- [`engine/src/state-machine.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/state-machine.ts)

Audience: developers, reviewers, integrators
Applies to version: v1.6.0
Rules spec: v3.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid (Canonical Phase Graph)

```mermaid
stateDiagram-v2
    direction LR

    [*] --> StartTurn

    StartTurn --> DeploymentPhase: system:init (deployment enabled)
    StartTurn --> AttackPhase: system:init (deployment disabled)
    StartTurn --> AttackPhase: system:advance
    StartTurn --> gameOver: system:victory | forfeit

    DeploymentPhase --> DeploymentPhase: deploy | quickDeploy | deploy:auto
    DeploymentPhase --> AttackPhase: deploy:complete | quickDeploy:complete | deploy:auto:complete
    DeploymentPhase --> gameOver: forfeit

    AttackPhase --> AttackResolution: attack | pass
    AttackPhase --> gameOver: forfeit | system:draw

    AttackResolution --> CleanupPhase: system:advance
    AttackResolution --> gameOver: attack:victory | forfeit

    CleanupPhase --> ReinforcementPhase: system:advance
    CleanupPhase --> gameOver: forfeit

    ReinforcementPhase --> ReinforcementPhase: reinforce
    ReinforcementPhase --> DrawPhase: system:advance | reinforce:complete | pass
    ReinforcementPhase --> gameOver: forfeit

    DrawPhase --> EndTurn: system:advance
    DrawPhase --> gameOver: forfeit

    EndTurn --> StartTurn: system:advance
    EndTurn --> gameOver: forfeit
```

## Source Links

- Rules spec: [`docs/gameplay/rules.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- Engine implementation: [`engine/src/turns.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)
- State-machine tests: [`engine/tests/state-machine.test.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/tests/state-machine.test.ts)
