# BankFlow QA Lab Architecture

BankFlow QA Lab starts as a bounded modular monolith. This gives a small portfolio team one deployable unit and one transactional database while preserving boundaries that can later become services. It processes synthetic data only; it never connects to a bank or moves real money.

## Review Path

1. Confirm the initial and target component diagrams.
2. Review domain invariants and consistency rules.
3. Use the extraction criteria before approving a service split.

Related decisions: [evolutionary architecture](adr/0001-evolutionary-architecture.md), [financial consistency](adr/0002-financial-consistency.md), and [technical decisions](TECHNICAL_DECISIONS.md).

## Initial State

```mermaid
flowchart LR
    User[Portfolio user] --> Web[React web client]
    Web --> API[Spring Boot REST API]
    subgraph App[Modular monolith]
      API --> Identity[Identity module]
      API --> Account[Account module]
      API --> Transaction[Transaction module]
      API --> Audit[Audit module]
      Transaction --> Outbox[Outbox publisher]
      Identity -. domain events .-> Audit
      Account -. domain events .-> Audit
      Transaction -. domain events .-> Audit
    end
    Identity --> DB[(PostgreSQL)]
    Account --> DB
    Transaction --> DB
    Audit --> DB
    Outbox --> DB
    API --> Obs[Actuator and Micrometer]
```

The module dependency direction is `api -> application -> domain`; infrastructure implements ports owned by each module. Modules may call another module only through a public application interface or a published domain event. Direct cross-module repository access is prohibited.

### Initial Tradeoffs

| Choice | Benefit | Cost or control |
|---|---|---|
| One deployable | Fast local setup and debugging | Scale is coarse-grained |
| One PostgreSQL instance | ACID transfer boundary | Schema ownership must be enforced |
| In-process module calls | Low latency and simple tests | Failures are less representative of distribution |
| Transactional outbox | Durable event intent | Publisher and cleanup add work |
| No gateway initially | Avoids an idle infrastructure layer | Client is coupled to one API origin |

## Target State

The target is an evolution path, not a Sprint 0 delivery promise.

```mermaid
flowchart LR
    User[Portfolio user] --> Web[React web client]
    Web --> Gateway[Spring Cloud Gateway]
    Gateway --> Identity[Identity service]
    Gateway --> Account[Account service]
    Gateway --> Transaction[Transaction service]
    Transaction --> Account
    Identity --> IDB[(Identity DB/schema)]
    Account --> ADB[(Account DB/schema)]
    Transaction --> TDB[(Transaction DB/schema)]
    Identity --> Bus[(Event transport)]
    Account --> Bus
    Transaction --> Bus
    Bus --> Audit[Audit service]
    Audit --> UDB[(Audit store)]
    Gateway --> Obs[Metrics and traces]
    Identity --> Obs
    Account --> Obs
    Transaction --> Obs
    Audit --> Obs
```

### Extraction Criteria

A module is eligible for extraction only when all applicable evidence exists:

- Its public API and events are versioned and covered by consumer/provider tests.
- It owns tables with no cross-module foreign keys or direct repository reads.
- Its independent release, scaling, security, or availability need is measured, not hypothetical.
- Idempotency keys, correlation IDs, retries, timeouts, and observability work across a process boundary.
- Failure drills prove replay and compensation without double movement.
- The operating cost is acceptable for the portfolio environment.

Suggested order: extract Identity when authentication lifecycle diverges; extract Audit when append volume or retention diverges; extract Transaction only after compensation tests; extract Account with a stable balance contract; add Gateway when at least two independently deployed APIs need one edge policy.

## Domain Model

| Context | Aggregate root | Owned entities/value objects | Purpose |
|---|---|---|---|
| Identity | `User` | `Credential`, `Role`, `UserStatus` | Synthetic user access and authorization |
| Account | `Account` | `Money`, `AccountStatus`, `BalanceSnapshot` | Account lifecycle and authoritative balance |
| Transaction | `Transfer` | `Movement`, `TransferStatus`, `IdempotencyKey` | Orchestrate paired debit/credit movements |
| Audit | `AuditRecord` | `Actor`, `CorrelationId`, `ChangeSet` | Immutable security and business evidence |

`Money` is `BigDecimal amount + ISO currency`. Construct it through a canonical factory that rejects excess scale, applies no implicit rounding, and normalizes comparison. Floating-point monetary values are forbidden.

### Invariants

- User identifiers and normalized login names are unique; disabled users cannot initiate commands.
- An account has one currency, a non-negative available balance unless an explicit overdraft policy is introduced, and a monotonic version.
- A transfer has distinct source and destination accounts, one currency across both accounts, and an amount greater than zero.
- A completed transfer contains exactly one debit and one credit for equal amounts; movement rows are immutable.
- A transfer idempotency key is unique within actor and operation scope; the same request hash returns the recorded outcome, while a different hash conflicts.
- Audit records are append-only and contain actor, action, subject, timestamp, outcome, and correlation ID.

### Commands and Events

| Context | Commands | Events |
|---|---|---|
| Identity | `RegisterUser`, `DisableUser`, `AssignRole` | `UserRegistered`, `UserDisabled`, `RoleAssigned` |
| Account | `OpenAccount`, `FreezeAccount`, `PostMovement` | `AccountOpened`, `AccountFrozen`, `MovementPosted` |
| Transaction | `InitiateTransfer`, `CompleteTransfer`, `CompensateTransfer` | `TransferInitiated`, `TransferCompleted`, `TransferFailed`, `TransferCompensated` |
| Audit | `AppendAuditRecord` | `AuditRecordAppended` |

Commands are imperative and may fail validation. Events use past tense and are immutable facts. Every externally retried command carries an idempotency key and correlation ID.

## Consistency Boundaries

In the monolith, transfer creation, debit, credit, outbox rows, and audit intent commit in one PostgreSQL transaction. After extraction, the Transaction service owns orchestration: reserve/debit, request credit, then complete; on terminal credit failure, post a compensating credit to the source. Retries consume the same idempotency key. There is no distributed two-phase commit.

Concurrency uses optimistic versions for ordinary updates and ordered row locks for a two-account transfer when contention requires locking. Lock accounts by stable account ID order to reduce deadlocks. A ledger movement is never updated or deleted; corrections are new reversing movements.

## Logical Data Model

```mermaid
erDiagram
  USERS ||--o{ USER_ROLES : has
  USERS ||--o{ ACCOUNTS : owns
  ACCOUNTS ||--o{ MOVEMENTS : records
  TRANSFERS ||--|{ MOVEMENTS : creates
  TRANSFERS ||--o{ OUTBOX_EVENTS : emits
  USERS ||--o{ IDEMPOTENCY_RECORDS : submits
  USERS ||--o{ AUDIT_RECORDS : acts

  USERS { uuid id PK string login UK string status bigint version }
  ACCOUNTS { uuid id PK uuid owner_id FK string currency decimal balance string status bigint version }
  TRANSFERS { uuid id PK uuid source_id uuid destination_id decimal amount string currency string status bigint version }
  MOVEMENTS { uuid id PK uuid account_id FK uuid transfer_id FK string direction decimal amount decimal balance_after timestamp posted_at }
  IDEMPOTENCY_RECORDS { uuid id PK uuid actor_id string scope string key string request_hash string status jsonb response timestamp expires_at }
  OUTBOX_EVENTS { uuid id PK string aggregate_type uuid aggregate_id string event_type jsonb payload timestamp occurred_at timestamp published_at }
  AUDIT_RECORDS { uuid id PK uuid actor_id string action string subject_type uuid subject_id string outcome uuid correlation_id jsonb details timestamp occurred_at }
  USER_ROLES { uuid user_id FK string role }
```

### PostgreSQL Rules

- Use `uuid` primary keys, `timestamptz` in UTC, `numeric(19,4)` for money, and explicit ISO currency checks.
- Add checks for positive transfer/movement amounts, allowed statuses/directions, source different from destination, and balance policy.
- Add unique constraints on normalized login, `(actor_id, scope, key)`, and one debit/credit direction per transfer/account as appropriate.
- Add indexes for account movement history, transfer status, unpublished outbox rows, correlation IDs, and audit time.
- Keep a `version bigint not null` on mutable aggregates. An update includes the expected version and increments it.
- Claim outbox rows with `FOR UPDATE SKIP LOCKED`; publication is at-least-once, so consumers deduplicate by event ID.
- Partition audit only after measured volume justifies it. Never use audit rows as the financial source of truth.

### Migration Ownership

Initially each module owns `db/migration/<module>` and a documented schema prefix; one application migration run preserves ordering. Cross-module foreign keys are temporary monolith safeguards and must be removed before extraction. After extraction, each service owns and deploys only its database migrations. Expand/migrate/contract is required for rolling compatibility.

## Repository Evolution

```text
bankflow/
|-- backend/
|   |-- pom.xml
|   |-- bankflow-application/
|   |-- identity-module/
|   |-- account-module/
|   |-- transaction-module/
|   `-- audit-module/
|-- frontend/
|-- qa/
|   |-- api/
|   |-- e2e/
|   |-- mobile/
|   |-- performance/
|   `-- resilience/
|-- infrastructure/
|   |-- compose/
|   `-- observability/
|-- docs/
`-- odd/
```

When extraction criteria are met, move module internals without rewriting domain code:

```text
services/{identity,account,transaction,audit}/
gateway/
frontend/
qa/{contract,e2e,mobile,performance,resilience}/
platform/{compose,observability}/
```

## Quality Attributes

| Attribute | Initial mechanism | Target evidence |
|---|---|---|
| Correctness | Aggregate tests, PostgreSQL integration tests | Reconciliation shows zero unpaired movements |
| Security | Deny-by-default authorization, synthetic identities | Negative authorization suite and audit trail |
| Reliability | ACID transaction, outbox, idempotency | Retry and compensation fault drills |
| Observability | Structured logs, metrics, correlation IDs | Trace joins request, transfer, movements, audit |
| Performance | Indexed queries and bounded payloads | Executed workload targets in [TEST_PLAN.md](TEST_PLAN.md) |
