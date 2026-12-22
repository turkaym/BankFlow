# Traceability Matrix

Status values are `PLANNED`, `EXECUTED-PASS`, `EXECUTED-FAIL`, or `BLOCKED`. All implementation rows are currently `PLANNED`.

| Requirement / risk | Acceptance focus | Planned evidence | Owner sprint | Status |
|---|---|---|---|---|
| BF-101 unauthorized access | Invalid and disabled users denied | Security unit and REST Assured report | 2 | PLANNED |
| BF-201 ownership isolation | User cannot read another account | API negative report | 3 | PLANNED |
| Money precision | Scale and bounds preserved | Domain parameterized tests plus PostgreSQL constraints | 3-4 | PLANNED |
| BF-301 paired movement | Equal debit and credit atomically persist | Testcontainers integration and reconciliation query | 4 | PLANNED |
| BF-302 duplicate retry | One transfer for concurrent same-key request | Concurrency integration and API report | 4 | PLANNED |
| Partial distributed operation | Compensation restores source exactly once | Fault-injection ledger evidence | 8 | PLANNED |
| Audit completeness | Security/business command has immutable audit | Integration query and mutation denial | 2-4 | PLANNED |
| BF-401 critical journey | Login, view account, transfer, confirmation | Playwright report and trace | 5 | PLANNED |
| API dependency failure | Timeout/error safely represented | WireMock suite | 6 | PLANNED |
| Capacity regression | Thresholds measured under fixed workload | k6 JSON and JMeter JTL with environment manifest | 7 | PLANNED |
| Observability continuity | Correlation joins logs, metrics, traces, audit | Trace and dashboard evidence | 9 | PLANNED |
| Mobile behavior | Critical journey on documented profile | Appium report | 10 | PLANNED |
| Delivery reproducibility | Clean runner executes declared checks | GitHub Actions artifacts | 11 | PLANNED |

Update this matrix in the same work unit as a requirement, risk, or check change. See [TEST_PLAN.md](TEST_PLAN.md) for evidence rules.
