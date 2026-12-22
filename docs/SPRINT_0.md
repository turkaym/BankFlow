# Sprint 0 Plan

Sprint 0 creates a trustworthy local foundation without application behavior. It is complete only when each finished task has observed evidence.

## Definition of Ready

- Outcome, acceptance criteria, dependencies, risks, estimate, and evidence path are explicit.
- Work fits the one-week sprint or is sliced by an ODD work unit.
- Required tools are available or the absence is documented.
- No real data, credentials, remote operation, paid service, or cloud provisioning is required.
- Architecture and stack decisions affected by the task have been reviewed.

## Definition of Done

- Acceptance criteria and focused checks pass with exact observed results.
- Documentation, tests/config, and rollback boundary are in the same work-unit commit.
- No placeholder secret or accidental credential is tracked.
- Traceability and ODD progress are updated.
- Branch and Conventional Commit rules are followed; worktree is clean after commit.
- Unavailable or skipped runtime checks are explicit; no result is inferred.

## Tasks

| ID | Estimate | Task and outputs | Acceptance / checks | Key risk |
|---|---:|---|---|---|
| BF-S0-01 | 13 pt | Planning baseline: architecture, ADRs, domain/data model, repository evolution, backlog, roadmap, test plan, traceability, stack, Sprint 0. | Links/paths resolve; diff check clean; secret scan clean; work-unit commit. | Dense docs become unverifiable or stale. |
| BF-S0-02 | 8 pt | Repository governance: README, contribution/agent guidance, ignore rules, environment template, ADR workflow, Maven/npm wrapper policy. | Fresh-clone instructions reviewed; branch rules documented; no secrets. | Governance exceeds portfolio needs. |
| BF-S0-03 | 8 pt | Local infrastructure: bounded Compose file, PostgreSQL health check, synthetic defaults, optional observability profiles. | `docker compose config`; startup/health only if resources permit; teardown evidence. | Tool/runtime unavailable or ports collide. |
| BF-S0-04 | 5 pt | Sprint closure: execute available checks, reconcile claims, update roadmap/traceability, capture limitations. | Evidence index; no unsupported pass; clean status. | Mistaking planned controls for executed results. |

Estimates are relative planning points, not hours. BF-S0-01 is intentionally one documentation work unit; subsequent tasks must not modify its conclusions silently.

## BF-S0-01 Detailed Checklist

- [x] Define initial and target architecture with extraction criteria and tradeoffs.
- [x] Define aggregates, invariants, commands, events, PostgreSQL model, concurrency, idempotency, audit, and migrations.
- [x] Define repository evolution, backlog, twelve one-week sprints, testing strategy, traceability, and stack research.
- [x] Record evidence policy and financial consistency decisions in ADRs.
- [x] Execute final repository checks; completion and observed evidence are recorded in the ODD task file.

## Outputs and Rollback

BF-S0-01 outputs are the planning files under `docs/`, three ADRs, and its update to `odd/tasks/sprint-0-foundation.md`. Rollback is the single work-unit commit; no runtime state, database, container, or remote resource is involved.

## Portfolio Learning Goals

- Explain why module boundaries are more important than deployment count.
- Demonstrate monetary precision, idempotency, optimistic concurrency, outbox, and compensation concepts.
- Design tests from risk and invariants rather than tool lists.
- Distinguish planned targets from observed evidence.
- Show how one domain can exercise API, UI, mobile, performance, resilience, observability, and delivery skills without pretending to be a real bank.

## Current Status

BF-S0-01 documentation and repository checks are complete; the work-unit commit is the final closure step. No application source, dependency installation, container, pipeline, or deployment belongs to this task.
