# Twelve-Week Roadmap

Each sprint is one week. Entry evidence prevents speculative starts; exit evidence prevents unsupported completion claims. Dates are assigned when execution begins.

| Sprint | Outcome | Entry evidence | Exit evidence |
|---|---|---|---|
| 0 | Planning and repository foundation | Authorized scope and constraints | Planning docs, governance, validated local infrastructure, clean work-unit commits |
| 1 | Modular backend skeleton and database | Sprint 0 checks pass; stack pins reviewed | Java build, module-boundary test, Flyway migration against PostgreSQL, health endpoint results |
| 2 | Identity and authorization | Identity story ready; threat cases listed | Unit/integration/API evidence for registration, login, denial, disable, and audit |
| 3 | Account lifecycle | Identity contract stable; account invariants reviewed | Open/read/freeze tests, ownership negatives, PostgreSQL constraint evidence |
| 4 | Atomic transfers and idempotency | Account concurrency tests pass | Paired movements, concurrent retries, rollback, and reconciliation evidence |
| 5 | React user workflows | API contract versioned; accessibility criteria ready | Type/build checks and Playwright critical path with trace/video policy |
| 6 | API and service virtualization depth | Stable critical APIs; risk matrix current | REST Assured suite, WireMock failure cases, schema/contract report |
| 7 | Performance baseline | Deterministic seed and representative workload defined | Executed k6 baseline, JMeter comparison, environment manifest, bottleneck notes |
| 8 | Resilience and compensation | Idempotency suite green; fault model approved | Timeout/retry/circuit-breaker/compensation drill with zero duplicate movement evidence |
| 9 | Observability and operations | Correlation contract implemented | Prometheus scrape, Grafana dashboard, trace continuity, alert-rule checks |
| 10 | Mobile web and cross-browser assurance | Stable responsive UI and emulator prerequisites | Appium smoke and Playwright browser matrix, or explicit blocked evidence |
| 11 | Delivery and portfolio closure | Required suites stable; no unresolved P0/P1 defect | CI evidence, traceability closure, architecture reassessment, portfolio report |

## Roadmap Controls

- Scope is reduced before quality controls are removed.
- Any sprint with an unresolved data-integrity defect exits as incomplete.
- Performance numbers are comparable only with the workload, environment, revision, and raw result attached.
- Service extraction remains `STRETCH`; it starts only if [architecture extraction criteria](ARCHITECTURE.md#extraction-criteria) are met.
- Sprint 0 detail is in [SPRINT_0.md](SPRINT_0.md); product ordering is in [BACKLOG.md](BACKLOG.md).
