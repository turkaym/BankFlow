# ADR 0001: Adopt an Evolutionary Modular Monolith

- Status: Accepted
- Date: 2026-12-22

## Context

BankFlow QA Lab needs meaningful boundaries and distributed-systems learning, but starts as a one-person synthetic portfolio with no demonstrated independent scaling or release need.

## Decision

Start with one Spring Boot deployable containing Identity, Account, Transaction, and Audit modules. Enforce public module interfaces, module-owned migrations, and domain events. Evolve toward separately deployed services and a Gateway only when the measurable extraction criteria in [ARCHITECTURE.md](../ARCHITECTURE.md#extraction-criteria) pass.

## Consequences

Local transactions and operations stay simple, and domain learning is not buried under infrastructure. The team must actively prevent direct repository coupling. Microservice failure modes are introduced deliberately through tests and later extraction, not simulated by premature deployments.

## Rejected Alternatives

- Microservices immediately: too much operational surface without evidence of need.
- Unstructured monolith: faster initially but creates unsafe extraction and unclear ownership.
- Serverless/cloud-first: violates local, no-cloud Sprint 0 constraints and adds cost/vendor concerns.
