# ADR 0002: Preserve Financial Consistency with Ledger Movements and Compensation

- Status: Accepted
- Date: 2026-12-22

## Context

Retries, concurrency, precision loss, and partial distributed work can duplicate or lose synthetic funds. The project must teach safe patterns even though it never handles real money.

## Decision

Represent amounts with Java `BigDecimal` and PostgreSQL `numeric(19,4)`. Represent transfers with immutable equal debit/credit movements. Initially commit transfer, movements, audit intent, and outbox atomically. Require scoped idempotency keys plus request hashes. After service extraction, use an orchestrated saga with explicit compensating movements and at-least-once event deduplication; never use naive distributed transactions.

## Consequences

Reconciliation and retries are testable. Corrections add reversing movements rather than rewriting history. Implementations must handle optimistic conflicts, deterministic lock order, event replay, and compensation failures.

## Rejected Alternatives

- `double` or floating-point storage: cannot represent decimal money reliably.
- Updating a balance without a ledger: weak auditability and reconciliation.
- Distributed two-phase commit: tight coupling and poor failure/operational characteristics for the target architecture.
- “Exactly once” messaging claims: transport delivery cannot provide the end-to-end business guarantee alone.
