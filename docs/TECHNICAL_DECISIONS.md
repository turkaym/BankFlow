# Technical Decisions

This register summarizes active decisions; ADRs hold the durable rationale.

| ID | Decision | Consequence |
|---|---|---|
| TD-001 | Start with a modular monolith. | One deployment and transaction boundary; enforce module APIs. |
| TD-002 | Use Java `BigDecimal` and PostgreSQL `numeric(19,4)` for money. | No float/double; reject unsupported scale without implicit rounding. |
| TD-003 | Model transfers as immutable paired movements. | Corrections use reversing entries; reconciliation is possible. |
| TD-004 | Use idempotency records and request hashes. | Safe retries; conflicting reuse receives a conflict response. |
| TD-005 | Use local ACID first, saga-style compensation after extraction. | No naive distributed transaction or two-phase commit. |
| TD-006 | Use optimistic versions and deterministic lock ordering. | Conflicts are explicit; deadlock risk is reduced. |
| TD-007 | Use a transactional outbox for externally visible events. | At-least-once publication requires deduplicating consumers. |
| TD-008 | Use synthetic data only. | No real banking integration, money, credentials, or personal data. |
| TD-009 | Evidence must be observed and revision-bound. | Plans and unexecuted targets cannot be reported as passing. |
| TD-010 | Use GitFlow branches with stacked-to-main delivery. | `main`, `develop`, `feature/*`, `fix/*`, `release/*`; ordered review slices. |
| TD-011 | Use Spring and frontend dependency managers/BOMs. | Do not override managed versions without an executed compatibility check. |
| TD-012 | Prefer k6 for code-first load gates; retain JMeter for comparative portfolio coverage. | Avoid duplicate scenarios unless they teach or validate a difference. |
| TD-013 | Prefer Playwright for web E2E; use Appium only for a bounded mobile-web smoke. | The expensive mobile layer stays small. |

## Open Decisions

- Exact authentication token/session design is decided with the Sprint 2 threat model.
- Event transport is selected only when service extraction is justified.
- Final quality thresholds are calibrated after repeatable observed baselines.
- Exact implementation dependency pins are captured in lockfiles/BOM output at the start of each implementation work unit.

See [ADR 0001](adr/0001-evolutionary-architecture.md), [ADR 0002](adr/0002-financial-consistency.md), and [ADR 0003](adr/0003-testing-evidence-policy.md).
