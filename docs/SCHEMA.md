# Database Schema

This document describes the PostgreSQL schema of every service. The Flyway migrations under
`<service>/src/main/resources/db/migration/` are the source of truth (OPS-2). If this file and a migration disagree,
the migration is correct and this file needs fixing. Never edit an applied migration. Add a new `V<n>__*.sql` instead.

## Ownership

Every service owns its own database and does not read or write another service's tables. One PostgreSQL 16 server holds one database
and one user per service. Names come from `.env.example`.

| Service              | Database          | User                | Migrations |
|----------------------|-------------------|---------------------|------------|
| auth-service         | `auth_db`         | `auth_user`         | V1–V2      |
| wallet-service       | `wallet_db`       | `wallet_user`       | V1–V7      |
| notification-service | `notification_db` | `notification_user` | V1–V2      |
| bank-simulator       | none (in-memory)  | none                | none       |

Shared conventions:

- Primary keys are application-generated `uuid`s. The only exception is `outbox.sequence_id`, an identity column.
- Money columns are `bigint` cents (MNY-1). They are never `numeric`, `double` or `float`.
- Timestamps are `timestamptz`. Defaults use `clock_timestamp()` rather than `now()`, so rows written in the same
  transaction still get distinct, increasing times.
- Status and kind columns are `text`. Where a `CHECK` constraint lists the allowed values, they are shown below.
- Each service's `V1__init.sql` is an empty placeholder.

---

## auth-service (`auth_db`)

### `users` (V2)

| Column          | Type          | Constraints                                       |
|-----------------|---------------|---------------------------------------------------|
| `id`            | `uuid`        | PK. Becomes the JWT `sub` (SEC-2)                 |
| `username`      | `varchar(20)` | NOT NULL, UNIQUE, `~ '^[a-z0-9_]{3,20}$'`         |
| `password_hash` | `text`        | NOT NULL. Only the hash is stored (SEC-6)         |
| `display_name`  | `varchar(50)` | NOT NULL, length ≥ 1                              |
| `administrator` | `boolean`     | NOT NULL, default `false`                         |

Indexes:

- `users_one_administrator`: a partial UNIQUE index on `(administrator) WHERE administrator`. It allows at most one
  admin account.

---

## wallet-service (`wallet_db`)

```
wallets 1──1 accounts 1──* ledger_entries *──1 postings
   │                                            (reference_type, reference_id)
   ├──* transfers (from / to)                     → transfers.id | bank_operations.id
   └──* bank_operations (DEPOSIT | WITHDRAWAL)
idempotency_records   (keyed by user_id, endpoint, request_key)
outbox                (relayed to Kafka)
```

### `wallets` (V2)

| Column         | Type          | Constraints                                   |
|----------------|---------------|-----------------------------------------------|
| `id`           | `uuid`        | PK                                            |
| `user_id`      | `uuid`        | NOT NULL, UNIQUE. One wallet per user         |
| `username`     | `varchar(20)` | NOT NULL, UNIQUE. A copy of the auth username |
| `display_name` | `varchar(50)` | NOT NULL                                      |
| `created_at`   | `timestamptz` | NOT NULL, default `clock_timestamp()`         |

A wallet and its account are inserted in the same transaction (`ledger/Wallets.java`). Transfers lock both wallet
rows with `SELECT … WHERE id IN (?,?) ORDER BY id FOR UPDATE`, which gives a deterministic lock order (CON-3).

### `accounts` (V2, guarded by V3)

| Column          | Type          | Constraints                                             |
|-----------------|---------------|---------------------------------------------------------|
| `id`            | `uuid`        | PK                                                      |
| `wallet_id`     | `uuid`        | UNIQUE, FK → `wallets`. Must equal `id` when set        |
| `system_name`   | `text`        | UNIQUE. `EXTERNAL_BANK` or `PAYOUT_HOLD`                |
| `balance`       | `bigint`      | NOT NULL, default 0                                     |
| `last_entry_at` | `timestamptz` | Time of the most recent entry                           |

Check constraints:

- An account is either a wallet account (`wallet_id = id`, `system_name IS NULL`) or a system account (`wallet_id IS
  NULL`, `system_name` is one of the two names above).
- `balance >= 0` unless the account is `EXTERNAL_BANK` (INV-3). `EXTERNAL_BANK` goes negative by the net amount
  deposited.

The migration seeds two system accounts (LED-2):

| id                                     | system_name     |
|----------------------------------------|-----------------|
| `00000000-0000-0000-0000-000000000001` | `EXTERNAL_BANK` |
| `00000000-0000-0000-0000-000000000002` | `PAYOUT_HOLD`   |

Triggers (V3):

- `account_starts_at_zero`: rejects an INSERT with a non-zero `balance` or a set `last_entry_at`.
- `ledger_manages_balance`: rejects an UPDATE of `balance` or `last_entry_at` unless it comes from inside another trigger
  (`pg_trigger_depth() = 0` is refused). The only code that can change a balance is therefore the `apply_entry` trigger
  on `ledger_entries` (LED-1).

Both triggers raise SQLSTATE `23514` (check_violation).

### `postings` (V2)

One row per business event. It groups the entries that must sum to zero (LED-3).

| Column           | Type   | Constraints                                         |
|------------------|--------|-----------------------------------------------------|
| `id`             | `uuid` | PK                                                  |
| `reference_type` | `text` | NOT NULL. `TRANSFER`, `DEPOSIT` or `WITHDRAWAL`     |
| `reference_id`   | `uuid` | NOT NULL. `transfers.id` or `bank_operations.id`    |

`reference_id` is polymorphic, so there is no foreign key on it. A withdrawal has two postings: the reservation when it
is requested, and then either settlement or reversal.

### `ledger_entries` (V2)

Append-only. Every write path inserts exactly two entries per posting.

| Column            | Type           | Constraints                                                  |
|-------------------|----------------|--------------------------------------------------------------|
| `id`              | `uuid`         | PK                                                           |
| `posting_id`      | `uuid`         | NOT NULL, FK → `postings`                                    |
| `account_id`      | `uuid`         | NOT NULL, FK → `accounts`                                    |
| `type`            | `text`         | NOT NULL. See the entry types below                          |
| `amount`          | `bigint`       | NOT NULL, `<> 0`. Negative is a debit, positive a credit     |
| `balance_after`   | `bigint`       | Set by trigger. NULL for system accounts (LED-4)             |
| `counterparty_id` | `uuid`         | FK → `wallets`. Only set on transfer entries                 |
| `note`            | `varchar(140)` | Only set on transfer entries                                 |
| `created_at`      | `timestamptz`  | NOT NULL. Set by trigger                                     |

Constraints and indexes:

- `UNIQUE (posting_id, account_id)`
- `ledger_statement` on `(account_id, created_at DESC, id DESC)`. Used for keyset pagination of statements.

Entry types written by the application (LED-3):

| Business event        | Debit (−x)      | Credit (+x)     | `type`                         |
|-----------------------|-----------------|-----------------|--------------------------------|
| Transfer A → B        | wallet A        | wallet B        | `TRANSFER_OUT` / `TRANSFER_IN` |
| Deposit succeeds      | `EXTERNAL_BANK` | wallet          | `DEPOSIT`                      |
| Withdrawal requested  | wallet          | `PAYOUT_HOLD`   | `WITHDRAWAL`                   |
| Withdrawal succeeds   | `PAYOUT_HOLD`   | `EXTERNAL_BANK` | `WITHDRAWAL`                   |
| Withdrawal fails      | `PAYOUT_HOLD`   | wallet          | `WITHDRAWAL_REVERSAL`          |

A failed deposit posts nothing.

Triggers:

| Trigger              | When                                  | Effect                                                                                                                                                                                                                                                                           |
|----------------------|---------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `apply_entry`        | BEFORE INSERT, per row                | Adds `amount` to `accounts.balance` and sets `last_entry_at = greatest(clock_timestamp(), last_entry_at + 1µs)`. Writes the new balance into `balance_after` (wallet accounts only) and that timestamp into `created_at`. The balance and the entry are therefore in the same transaction, and `created_at` strictly increases within an account (INV-2, INV-6). |
| `immutable_entries`  | BEFORE UPDATE/DELETE/TRUNCATE, per statement | Raises `Ledger history is immutable` (LED-1).                                                                                                                                                                                                                                    |
| `balanced_entries`   | AFTER INSERT, deferred to commit      | Checks that the posting has exactly 2 entries summing to 0. Otherwise raises `23514` (INV-1).                                                                                                                                                                                       |
| `balanced_posting`   | AFTER INSERT on `postings`, deferred  | The same check, so a posting with no entries cannot commit.                                                                                                                                                                                                                       |

The application checks the balance under the wallet row lock and rejects the request with `INSUFFICIENT_FUNDS`
(`ledger/Wallets.java`). The `accounts.balance` CHECK runs inside `apply_entry`'s UPDATE and is a backstop. If an
overdraft gets past the application check, the insert fails and nothing commits.

### `transfers` (V2)

| Column           | Type           | Constraints                     |
|------------------|----------------|---------------------------------|
| `id`             | `uuid`         | PK. Also the posting's `reference_id` |
| `from_wallet_id` | `uuid`         | NOT NULL, FK → `wallets`        |
| `to_wallet_id`   | `uuid`         | NOT NULL, FK → `wallets`        |
| `amount`         | `bigint`       | NOT NULL, `> 0`                 |
| `note`           | `varchar(140)` |                                 |
| `created_at`     | `timestamptz`  | NOT NULL                        |

- CHECK `from_wallet_id <> to_wallet_id`
- `transfers_daily` on `(from_wallet_id, created_at)`. Used for the daily-limit sum (MNY-3).

### `bank_operations` (V5, index in V7)

Deposits and withdrawals that go through the bank.

| Column           | Type          | Constraints                                         |
|------------------|---------------|-----------------------------------------------------|
| `id`             | `uuid`        | PK. Sent to the bank as the reference (DEP-2, WDR-2)|
| `wallet_id`      | `uuid`        | NOT NULL, FK → `wallets`                            |
| `kind`           | `text`        | NOT NULL. `DEPOSIT` or `WITHDRAWAL`                 |
| `amount`         | `bigint`      | NOT NULL, `> 0`                                     |
| `status`         | `text`        | NOT NULL, default `PENDING`. `PENDING`, `SUCCEEDED` or `FAILED` |
| `failure_reason` | `text`        | The reason given by the bank when `FAILED`          |
| `created_at`     | `timestamptz` | NOT NULL                                            |
| `completed_at`   | `timestamptz` | NULL exactly when `status = 'PENDING'` (CHECK)      |

Indexes:

- `bank_operations_history` on `(wallet_id, kind, created_at DESC, id DESC)`. Used for the per-wallet list endpoints.
- `bank_operations_pending_age` on `(created_at) WHERE status = 'PENDING'`. Used by the reconciliation job (V7).

Applying a result (RES-6) works as follows. The webhook, the reconciliation job and duplicate deliveries all call
`BankOperations.applyResult`. It does `SELECT … FOR UPDATE` on the row and returns without changes if the status is no
longer `PENDING`. Otherwise it posts the entries and sets `status`, `failure_reason` and `completed_at` in the same
transaction. A timeout or 5xx from the bank leaves the row `PENDING` (RES-4/5).

### `idempotency_records` (V4)

| Column            | Type          | Constraints                                   |
|-------------------|---------------|-----------------------------------------------|
| `user_id`         | `uuid`        | PK part                                       |
| `endpoint`        | `text`        | PK part, e.g. `/api/v1/transfers`             |
| `request_key`     | `varchar(64)` | PK part, length ≥ 1 (IDM-1)                   |
| `request_body`    | `text`        | NOT NULL. Canonical JSON, compared on replay (IDM-5) |
| `response_status` | `smallint`    | NOT NULL, 200–299. Only successes are stored (IDM-3) |
| `response_body`   | `text`        | NOT NULL                                      |
| `location`        | `text`        | NOT NULL                                      |

The primary key is `(user_id, endpoint, request_key)` (IDM-2). The record is inserted in the same transaction as the
operation (IDM-4). Concurrent requests with the same key take `pg_try_advisory_xact_lock(hashtextextended(key))`. A
request that loses and finds no stored response gets `409 REQUEST_IN_PROGRESS` (IDM-6). Records are never deleted,
which satisfies the 24-hour minimum of IDM-7.

### `outbox` (V6)

| Column         | Type          | Constraints                                  |
|----------------|---------------|----------------------------------------------|
| `sequence_id`  | `bigint`      | PK, `GENERATED ALWAYS AS IDENTITY`           |
| `event_id`     | `uuid`        | NOT NULL, UNIQUE (EVT-4)                     |
| `aggregate_id` | `uuid`        | NOT NULL. Used as the Kafka message key      |
| `envelope`     | `jsonb`       | NOT NULL. The full event as published        |
| `sent_at`      | `timestamptz` | NULL until the relay has published the row   |

Indexes:

- `outbox_pending` on `(sequence_id) WHERE sent_at IS NULL`
- `outbox_pending_aggregate` on `(aggregate_id, sequence_id) WHERE sent_at IS NULL`

Rows are inserted in the business transaction (EVT-1). `OutboxRelay` claims the oldest unsent row that has no earlier
unsent row for the same aggregate, using `FOR UPDATE SKIP LOCKED`. This keeps per-aggregate order (EVT-2) when several
relays run. After the Kafka send is acknowledged, the relay sets `sent_at`.

---

## notification-service (`notification_db`)

### `processed_events` (V2)

| Column         | Type          | Constraints                            |
|----------------|---------------|----------------------------------------|
| `event_id`     | `uuid`        | PK                                     |
| `processed_at` | `timestamptz` | NOT NULL, default `clock_timestamp()`  |

The consumer runs `INSERT … ON CONFLICT DO NOTHING`. If no row was inserted, the event is a duplicate and is skipped
(EVT-4, NTF-2). In the same transaction, the consumer inserts all of the event's notifications.

### `notifications` (V2)

| Column         | Type          | Constraints                                     |
|----------------|---------------|-------------------------------------------------|
| `id`           | `uuid`        | PK                                              |
| `event_id`     | `uuid`        | NOT NULL, FK → `processed_events`               |
| `user_id`      | `uuid`        | NOT NULL. The recipient                         |
| `type`         | `text`        | NOT NULL                                        |
| `text`         | `text`        | NOT NULL                                        |
| `read`         | `boolean`     | NOT NULL, default `false`                       |
| `reference_id` | `uuid`        | NOT NULL. The transfer or bank operation ID     |
| `created_at`   | `timestamptz` | NOT NULL, default `clock_timestamp()`           |

Constraints and indexes:

- `UNIQUE (event_id, user_id)`: one notification per recipient per event.
- `notifications_user_page` on `(user_id, created_at DESC, id DESC)`
- `notifications_unread` on `(user_id, created_at DESC, id DESC) WHERE NOT read`

---

## How the schema enforces the invariants

| Invariant | Enforced by |
|-----------|-------------|
| INV-1 entries sum to zero | Deferred triggers `balanced_entries` / `balanced_posting`, and the immutable ledger |
| INV-2 balance = sum of entries | `apply_entry` is the only writer of `balance`, guarded by `ledger_manages_balance` |
| INV-3 no negative wallet / hold balance | `accounts` CHECK constraint |
| INV-4 PAYOUT_HOLD = pending withdrawals | Reservation and settlement/reversal are posted in the same transaction as the `bank_operations` status change |
| INV-5 EXTERNAL_BANK = withdrawals − deposits | Only succeeded bank operations post against `EXTERNAL_BANK` |
| INV-6 `balance_after` chain | `apply_entry` computes it under the row lock taken by its `UPDATE`, and `created_at` strictly increases per account |
