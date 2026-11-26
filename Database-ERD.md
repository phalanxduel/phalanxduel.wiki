# Database ERD

Authoritative database model for the current server persistence layer.

Canonical sources:
- [`server/src/db/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/db/schema.ts)
- [`server/src/ladder.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/ladder.ts)
- [Interactive 21-Table Drizzle ERD (`phalanxduel.com/library/`)](https://phalanxduel.com/library/)
Audience: developers, maintainers, data reviewers
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid ERD (Postgres via Drizzle)

```mermaid
erDiagram
    USERS ||--o{ MATCHES : "player_1_id"
    USERS ||--o{ MATCHES : "player_2_id"
    USERS ||--o{ ELO_SNAPSHOTS : "user_id"

    USERS {
        uuid id PK
        text gamertag
        text gamertag_normalized
        int suffix
        text email
        text password_hash
        int elo
        text favorite_suit
        text tagline
        text avatar_icon
        timestamp created_at
        timestamp updated_at
    }

    MATCHES {
        uuid id PK
        uuid player_1_id FK
        uuid player_2_id FK
        text player_1_name
        text player_2_name
        text bot_strategy
        jsonb config
        jsonb state
        jsonb action_history
        jsonb transaction_log
        jsonb outcome
        text status
        timestamp created_at
        timestamp updated_at
    }

    ELO_SNAPSHOTS {
        uuid id PK
        uuid user_id FK
        text category
        int elo
        int k_factor
        int window_days
        int matches_in_window
        int wins_in_window
        timestamp computed_at
    }
```

## Notes

- `users` to `matches` is role-based (`player_1_id`, `player_2_id`), nullable for guest sessions.
- `matches` stores canonical game payloads as JSONB snapshots and logs.
- `elo_snapshots` stores rolling ladder snapshots by category (`pvp`, `sp-random`, `sp-heuristic`, `sp-mcts`).
- For the full auto-generated 21-table Drizzle schema (including `player_ratings`, `match_results`, `match_actions`, `seasons`, `achievements`, `cosmetic_products`, and audit logs), inspect the **[Interactive Architecture & Reference Library](https://phalanxduel.com/library/)**.

## Related References

- API map: [[API-Surface-Diagram]]
- Runtime flow: [[Runtime-Sequence-Diagram]]
- Technical guide: [[Technical-Tutorial]]
