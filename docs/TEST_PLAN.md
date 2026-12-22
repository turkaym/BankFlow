# Risk-Based Test Plan

The strategy protects financial correctness first, then authorization, reliability, operability, performance, and presentation. This document is a plan: no application test, metric, container, pipeline, or deployment has run as part of BF-S0-01.

See [traceability](TRACEABILITY_MATRIX.md), [testing evidence ADR](adr/0003-testing-evidence-policy.md), and [roadmap](ROADMAP.md).

## Risk Register

| Risk | Impact | Primary controls |
|---|---|---|
| Duplicate debit/credit on retry | Critical | Idempotency, concurrency tests, reconciliation |
| Partial transfer | Critical | Transaction tests initially; compensation drills after extraction |
| Precision or rounding loss | Critical | BigDecimal property/boundary tests and database scale checks |
| Unauthorized account access | High | Security unit/API/E2E negative tests |
| Audit omission or mutation | High | Transaction integration and append-only constraint tests |
| Lost/out-of-order event | High | Outbox integration, replay, consumer deduplication |
| Unbounded latency under load | Medium | Query analysis, k6 thresholds, resource observations |
| Misleading portfolio evidence | High | Evidence manifest and “not executed” policy |

## Test Pyramid

| Layer | Purpose | Planned tools | Frequency |
|---|---|---|---|
| Domain/unit | Invariants, state transitions, money rules | JUnit, Mockito only at true collaborators | Every change |
| Module/component | Application use cases and module boundaries | Spring test slices, architecture tests | Every change |
| Integration | PostgreSQL, Flyway, outbox, locking | Testcontainers | Every change where runner supports containers |
| API/contract | HTTP semantics, auth, idempotency | REST Assured, WireMock | Every change |
| UI E2E | Critical user journeys and accessibility checks | Playwright | Pull request smoke; scheduled breadth |
| Mobile web | One representative mobile path | Appium | Scheduled or milestone |
| Performance | Capacity, latency, soak, contention | k6 primary; JMeter comparative | Milestone and before release |
| Resilience | Timeout, retry, circuit, compensation | WireMock/fault proxy and targeted scripts | Milestone and boundary changes |

## Scope and Environments

`local`: developer process plus isolated PostgreSQL; fastest focused tests. `integration`: ephemeral dependencies, deterministic seed, production-like configuration without credentials. `CI`: clean runner with pinned tools and retained reports. No staging, cloud, or production environment exists yet.

In scope: domain, database, API, web, mobile-web smoke, performance, resilience, security authorization, accessibility basics, observability, migration, and recovery evidence. Out of scope: real bank interfaces, real payment rails, real personal data, production penetration certification, native mobile apps, paid device farms, cloud provisioning, and regulatory certification.

## Test Data

- Generate synthetic names, identifiers, balances, and credentials from documented seeds.
- Use unique run IDs and resettable fixtures; tests must not depend on order.
- Include zero, minimum unit, maximum supported amount, scale overflow, same-account, currency mismatch, frozen account, insufficient funds, duplicate key, and concurrent request cases.
- Never copy logs, credentials, account numbers, or personal information from a real system.
- Preserve failed-run data only when sanitized and tied to the evidence manifest.

## Traceability and Evidence

Every P0/P1 story maps to risk, acceptance criteria, automated checks, and an evidence path in [TRACEABILITY_MATRIX.md](TRACEABILITY_MATRIX.md). Evidence includes command, UTC timestamp, commit SHA, environment/tool versions, exit code, summary, and report path. Screenshots alone do not prove API or data integrity.

## Entry and Exit

Feature test entry requires approved acceptance criteria, identified invariants/risks, stable interface, synthetic fixtures, deployable build, and no blocking environment defect. Release test entry additionally requires migrations, observability, rollback/compensation notes, and a frozen candidate revision.

Feature exit requires required automated checks passing, acceptance criteria traced, no open P0/P1 defect, and evidence retained. Release exit requires critical E2E, reconciliation, migration, security, resilience, and performance evidence; every waiver has owner, rationale, expiry, and residual risk.

## Defect Lifecycle

States: `New -> Triaged -> Ready -> In Progress -> Fixed -> Retest -> Closed`, with `Rejected`, `Duplicate`, or `Deferred` requiring rationale. Severity reflects impact; priority reflects scheduling. P0 is data loss/security compromise or inability to test. P1 is critical journey failure without safe workaround. Reopen when observed behavior still violates criteria.

Each defect records revision, environment, synthetic data seed, steps, expected/actual result, evidence, severity, risk link, and suspected scope. Financial defects also record correlation and idempotency keys.

## Quality Targets

These are release gates to validate later, not achieved metrics:

- Zero known unpaired movements or duplicate completed transfers.
- 100% automated coverage of declared financial invariants and P0 acceptance criteria.
- No open P0/P1 defect at release exit.
- Changed domain code target: at least 90% line and 80% branch coverage, with mutation testing considered later; coverage never substitutes for assertions.
- Critical API target under the defined baseline workload: p95 below 500 ms and error rate below 1%; refine after the first observed baseline.
- Critical Playwright journey passes on the supported browser matrix; accessibility checks have no serious/critical finding.
- Recovery point objective is not applicable before deployment; local restore/rebuild steps must be reproducible.

## Current Execution Status

As of 2026-12-22, only documentation/repository checks listed in the BF-S0-01 task record may be claimed. Application tests, containers, pipelines, dashboards, deployments, load tests, and quality metrics are `NOT EXECUTED`.
