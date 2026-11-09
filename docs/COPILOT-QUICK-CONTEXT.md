# Copilot Quick Context — WACRM SaaS

Read `docs/PROJECT-CONSTITUTION.md` before substantial changes. It is authoritative.

## Product and stack

- Multi-tenant WhatsApp CRM SaaS; implement only the current roadmap phase.
- Laravel 13 / PHP 8.3+, official Laravel React starter kit, Inertia, React, TypeScript.
- MySQL first; PostgreSQL compatibility is a tested requirement.
- Windows development, GitHub Copilot Free, eventual Linux VPS deployment.

## Architecture

- Modular monolith; one deployable app, clear domain boundaries.
- Controllers coordinate HTTP only. Form Requests validate/authorize input.
- Application use cases coordinate workflows; domain code owns business rules.
- Infrastructure adapters own database/provider/queue details.
- Use contracts for real boundaries and provider variation; avoid speculative abstractions and trivial repository wrappers.
- React is presentation/interaction, never the security boundary.

## Mandatory security

- Enforce tenant ownership server-side for every read/write/export/job/API action.
- Fail closed if tenant context is missing. Test cross-tenant denial.
- Never trust workspace IDs, role names, ownership, prices, or entitlements from the browser.
- Keep secrets out of source control, frontend code, logs, and exceptions.
- Validate all input; use policies, CSRF protection, rate limits, secure sessions, and least privilege.
- Verify webhook signatures and make event processing idempotent when webhooks are implemented.

## Database and reliability

- Prefer Laravel migrations/query builder and portable SQL.
- Avoid vendor-specific SQL and assumptions about collation/JSON behavior.
- Test important migrations/queries on MySQL and PostgreSQL.
- Paginate/chunk large datasets; prevent N+1 queries.
- Queue slow work. Jobs must handle retries/failures safely; do not assume exactly-once external delivery.

## Quality gate

- Add tests for behavior, validation, authorization, tenant isolation, and failure paths.
- Run relevant tests, formatting, and static analysis.
- Update docs and inspect the diff.
- Do not implement later phases, add unrelated dependencies, weaken tests, or claim checks passed without running them.
- If a requirement is ambiguous or a command fails, stop, explain the evidence, and ask/resolve before continuing.
