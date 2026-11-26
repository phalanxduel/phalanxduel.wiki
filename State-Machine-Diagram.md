# State Machine Diagram

Mermaid state diagram for the canonical Phalanx: Duel phase machine.

Canonical source:
- [`../game/engine/src/state-machine.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/state-machine.ts)
Audience: developers, reviewers, integrators
Last verified: 2026-11-26

## Mermaid (Canonical Phase Graph)

```mermaid
stateDiagram-v2
    direction LR

    [*] --> StartTurn

    StartTurn --> DeploymentPhase: system init deployment enabled
    StartTurn --> AttackPhase: system init deployment disabled
    StartTurn --> AttackPhase: system advance
    StartTurn --> gameOver: system victory

    DeploymentPhase --> DeploymentPhase: deploy
    DeploymentPhase --> AttackPhase: deploy complete
    DeploymentPhase --> gameOver: forfeit

    AttackPhase --> AttackResolution: attack
    AttackPhase --> AttackResolution: pass
    AttackPhase --> gameOver: forfeit

    AttackResolution --> CleanupPhase: system advance
    AttackResolution --> gameOver: attack victory

    CleanupPhase --> ReinforcementPhase: system advance

    ReinforcementPhase --> ReinforcementPhase: reinforce
    ReinforcementPhase --> DrawPhase: system advance
    ReinforcementPhase --> DrawPhase: reinforce complete
    ReinforcementPhase --> gameOver: forfeit

    DrawPhase --> EndTurn: system advance
    EndTurn --> StartTurn: system advance
```

## Source Links

- Rules spec: [`docs/gameplay/rules.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- Engine implementation: [`engine/src/turns.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)
- State-machine tests: [`engine/tests/state-machine.test.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/tests/state-machine.test.ts)
