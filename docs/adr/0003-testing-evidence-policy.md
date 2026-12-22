# ADR 0003: Report Quality Only from Observed Evidence

- Status: Accepted
- Date: 2026-12-22

## Context

A portfolio spanning many tools can easily present plans, generated reports, or configured pipelines as successful execution. That undermines review trust.

## Decision

A result is claimable only when its command or scenario was executed and observed against a named revision and environment. Store command, timestamp, tool versions, exit code, summary, and artifact path. Mark planned, skipped, unavailable, failed, and blocked work explicitly. Screenshots supplement but do not replace machine-readable evidence.

## Consequences

Documentation may show incomplete work, which is more credible than fabricated completeness. CI, containers, metrics, tests, and deployments remain `NOT EXECUTED` until run. Thresholds are targets until measured.

## Rejected Alternatives

- Treating configuration presence as success: configuration can be invalid or environment-specific.
- Requiring every optional tool before progress: blocks incremental learning and encourages shallow checks.
- Coverage as the sole quality gate: high coverage does not prove financial invariants or useful assertions.
