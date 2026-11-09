# ADR 0001: Use a Modular Monolith

- **Status:** Accepted for initial development
- **Date:** 2026-10-25

## Context

The product is being built incrementally by a small team/solo developer. Early microservices would add deployment, observability, networking, and consistency costs before scale requirements are measured.

## Decision

Use one Laravel application with explicit module boundaries, shared deployment, and queues for asynchronous work. Use Inertia and React in the same repository. Isolate external providers behind contracts/adapters when a real variation boundary exists.

## Consequences

### Benefits

- Simpler local development and deployment.
- Straightforward transactions and testing.
- Lower operational overhead.
- Clear migration path to extract workloads if justified.

### Costs and safeguards

- Modules can become coupled if boundaries are ignored.
- Enforce dependency direction, module ownership, architecture tests where useful, and reviewed ADRs.
- Extract services only when metrics or organizational needs justify the cost.
