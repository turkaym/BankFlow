# Sprint 0 — BankFlow QA Lab Foundation

## Objective

Create the verified planning and repository foundation for BankFlow QA Lab before application features are implemented.

## Problem and why

The project spans backend development, QA automation, performance, resilience, observability, and delivery. Without explicit boundaries, contracts, and evidence rules, it would become an oversized demo with unverifiable claims. Sprint 0 establishes a professional, incremental baseline.

## Authorized scope

- Initial and target architecture.
- Component, domain, and data models.
- Repository structure and engineering conventions.
- Product backlog, roadmap, testing strategy, stack compatibility matrix, and Sprint 0 plan.
- Local, synthetic-data-only development baseline.
- Git repository and non-secret configuration conventions.

## Constraints

- No real banking integration, real money, paid service, cloud provisioning, or real credential.
- Technical artifacts are written in English.
- Results are reported only when backed by observed execution evidence.
- The initial architecture must remain simpler than the target microservice architecture.
- Financial amounts use `BigDecimal`; distributed operations use idempotency and compensation rather than naive distributed transactions.

## Delivery strategy

- Strategy: `ask-on-risk`.
- Forecast: approximately 1,200–1,800 authored lines across planning and repository-foundation artifacts.
- Review implication: chained delivery should be considered before the first work-unit commit because the forecast exceeds 400 lines.
- Chain strategy: `stacked-to-main` (user-selected).

## Tasks

- [x] **BF-S0-01 — Produce the initial planning baseline**
  - Route: delegated; multi-file documentation and compatibility research exceed the inline evidence budget.
  - Acceptance: architecture, diagrams, domain/data models, repository structure, backlog, sprint roadmap, test strategy, compatible stack versions, and detailed Sprint 0 tasks are documented.
  - Checks: documentation links resolve; Mermaid diagrams parse structurally; no unsupported execution claims appear.
- [ ] **BF-S0-02 — Establish repository governance**
  - Route: delegated; multiple non-trivial repository files are required.
  - Acceptance: Git is initialized; branch conventions, contribution rules, agent rules, ignore rules, environment examples, and ADR process exist.
  - Checks: repository status is clean after the work-unit commit; no secrets are tracked.
- [ ] **BF-S0-03 — Add the local infrastructure baseline**
  - Route: delegated; infrastructure, configuration, and documentation must remain coherent.
  - Acceptance: Docker Compose defines isolated local PostgreSQL and supporting profiles needed by Sprint 0 only; health checks and synthetic defaults are documented.
  - Checks: Compose configuration validates; containers are started only if local tooling and resources permit.
- [ ] **BF-S0-04 — Validate and close Sprint 0**
  - Route: delegated verification; commands and document structure require independent observed checks.
  - Acceptance: all completed outcomes have evidence; skipped/unavailable checks and limitations are explicit; the roadmap and portfolio summary reflect only verified work.
  - Checks: focused repository checks, documentation references, and infrastructure validation are recorded.

## Progress and evidence

- Task tracking file created before application source writes.
- Engram mirror: synchronized as `odd/sprint-0-foundation/tasks`.
- BF-S0-01 route: bounded implementation worker using injected `cognitive-doc-design` and `work-unit-commits` skills.
- BF-S0-01 authored artifacts: architecture, ADRs, backlog, roadmap, test plan, traceability, technical decisions, stack baseline, and Sprint 0 detail.
- BF-S0-01 verification: `git diff --cached --check` returned no output; local Markdown path check found 0 missing targets; Mermaid fence check passed; credential-signature scan found 0 matches; staged scope contained only the 12 allowed files.
- BF-S0-01 authored-line count: 672 added lines from `git diff --cached --numstat` before this evidence update.
- BF-S0-01 work-unit commit identity: `docs(planning): establish BankFlow delivery blueprint` on `feature/sprint-0-planning`.
- Native review route: `stacked-to-main`; this commit is the first review slice.

## Next step

After BF-S0-01 verification and commit, execute BF-S0-02 as the next stacked work unit.
