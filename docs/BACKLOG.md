# Prioritized Product Backlog

This backlog orders portfolio outcomes by dependency and risk. Scope tags are `MVP`, `PORTFOLIO`, and `STRETCH`; priority is `P0` through `P3`.

See the [roadmap](ROADMAP.md), [architecture](ARCHITECTURE.md), and [traceability matrix](TRACEABILITY_MATRIX.md).

## Epics and Stories

| ID | Epic | User story | Acceptance criteria | Dependencies | Priority / scope |
|---|---|---|---|---|---|
| BF-001 | Foundation | As a contributor, I can build and test from documented local prerequisites. | Reproducible commands; no secret committed; evidence paths defined. | None | P0 / MVP |
| BF-002 | Foundation | As a reviewer, I can understand boundaries and decisions. | Diagrams, ADRs, domain/data model, and roadmap cross-link. | BF-001 | P0 / MVP |
| BF-101 | Identity | As a synthetic user, I can register and authenticate securely. | Unique login; password hash only; invalid/disabled access denied; audit written. | BF-001 | P0 / MVP |
| BF-102 | Identity | As an administrator, I can assign roles and disable users. | Authorization enforced; changes versioned and audited. | BF-101 | P1 / MVP |
| BF-201 | Accounts | As a user, I can open and view my account. | ISO currency fixed; ownership enforced; opening balance policy tested. | BF-101 | P0 / MVP |
| BF-202 | Accounts | As a user, I can view immutable movement history. | Stable ordering and pagination; balance-after shown; other users denied. | BF-201 | P0 / MVP |
| BF-301 | Transfers | As a user, I can transfer synthetic funds once. | BigDecimal validation; debit equals credit; atomic completion; audit and correlation ID. | BF-201 | P0 / MVP |
| BF-302 | Transfers | As a client, I can safely retry a transfer. | Same key/hash returns prior result; changed hash conflicts; concurrent retry creates one transfer. | BF-301 | P0 / MVP |
| BF-303 | Transfers | As an operator, I can reconcile movements. | Completed transfers have paired movements; anomalies report without mutating history. | BF-301 | P1 / PORTFOLIO |
| BF-401 | Web | As a user, I can navigate account and transfer workflows accessibly. | Loading/error/empty states; keyboard path; responsive layout; no secret in bundle. | BF-101, BF-201 | P1 / MVP |
| BF-501 | QA | As a reviewer, I can trace risks to automated evidence. | Unit, integration, API, and E2E suites publish machine-readable results. | BF-101 onward | P0 / MVP |
| BF-502 | QA | As a tester, I can run deterministic synthetic scenarios. | Seed reset; unique data; no production-derived values. | BF-001 | P0 / MVP |
| BF-503 | QA | As a tester, I can validate mobile browser behavior. | Appium smoke path on one documented emulator/browser profile. | BF-401 | P2 / PORTFOLIO |
| BF-504 | Performance | As an operator, I can assess critical API capacity. | k6 baseline and JMeter comparison use declared workload and thresholds. | BF-301 | P2 / PORTFOLIO |
| BF-505 | Resilience | As an operator, I can prove retries do not duplicate money. | Injected timeout/failure demonstrates idempotency and compensation evidence. | BF-302 | P1 / PORTFOLIO |
| BF-601 | Observability | As an operator, I can follow a transfer end to end. | Logs, metrics, traces, and audit share correlation identifiers. | BF-301 | P1 / PORTFOLIO |
| BF-602 | Observability | As a reviewer, I can inspect local dashboards. | Prometheus scrape and Grafana dashboard are versioned and verified locally. | BF-601 | P2 / PORTFOLIO |
| BF-701 | Delivery | As a contributor, I receive fast CI feedback. | GitHub Actions runs build/test/security checks with retained evidence. | BF-001, BF-501 | P1 / MVP |
| BF-702 | Delivery | As a reviewer, I can compare a second pipeline implementation. | Azure YAML mirrors critical checks without remote execution claims. | BF-701 | P3 / STRETCH |
| BF-801 | Evolution | As an architect, I can demonstrate a safe module extraction. | Criteria met; contract tests; independent schema; fault drill. | BF-505, BF-601 | P3 / STRETCH |

## Backlog Rules

- A story enters a sprint only when its risk, acceptance criteria, data, dependencies, and evidence location are explicit.
- A quality target is not “met” until an observed command or review artifact proves it.
- Appium, JMeter, a second pipeline, service extraction, and cloud deployment cannot displace core correctness work.
- New financial behavior requires an invariant and a traceability entry before implementation.
