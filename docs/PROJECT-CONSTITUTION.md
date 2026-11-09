# Project Constitution — WACRM-Inspired SaaS

**Status:** Initial baseline  
**Applies to:** All production application code, tests, migrations, jobs, integrations, and frontend code.

## 1. Product goal

Build a secure, maintainable, multi-tenant WhatsApp CRM SaaS inspired by the workflows of the open-source WACRM project. The product may eventually include contacts, shared inbox, WhatsApp messaging, pipelines, campaigns, automations, AI assistance, public APIs, reporting, and paid subscriptions.

Do not implement future features before their planned phase. Architecture should enable evolution without building speculative abstractions.

## 2. Required stack

- PHP 8.3+ and Laravel 13.
- Official Laravel React starter kit, Inertia.js, React, TypeScript, Tailwind CSS, and the starter kit's accessible UI primitives.
- MySQL as the initial development database.
- PostgreSQL compatibility is a tested requirement for portable application behavior.
- Git, Composer, Node.js/npm, automated tests, static analysis, and formatting checks.
- Redis/queue infrastructure may be added when a feature requires it; do not make it a prerequisite for the first milestone without need.

Pin supported dependency ranges through Composer and npm lockfiles. Never silently upgrade major dependencies during feature work.

## 3. Architectural style

Use a **modular monolith**. Maintain one deployable Laravel application with explicit module boundaries. Consider separate services only after measured operational or scaling needs justify them.

Keep framework-specific details at the edges:

- HTTP controllers translate requests into application actions and return responses.
- Form Request classes validate and authorize request input.
- Application use cases coordinate a single business operation.
- Domain code owns business rules and invariants.
- Infrastructure adapters handle persistence, external APIs, queues, storage, and other technical details.
- React pages render UI and manage interaction; they do not own business authorization or duplicate server-side business rules.

Suggested module boundaries as they become necessary: Identity, Tenancy, Contacts, Conversations, Messaging, WhatsApp, Pipelines, Campaigns, Automations, Reporting, Billing, and Platform Administration.

Do not create empty modules or layers just to match a diagram. Introduce abstractions when they protect a real boundary or make meaningful testing and change easier.

## 4. SOLID and design patterns

- **Single Responsibility:** each class has one coherent reason to change.
- **Open/Closed:** provider variation should be added through stable contracts and adapters where variation is real.
- **Liskov Substitution:** implementations honor the behavior, error semantics, and guarantees of their contracts.
- **Interface Segregation:** prefer focused interfaces over broad interfaces.
- **Dependency Inversion:** application/domain policy must not depend directly on low-level provider SDKs.

Use Strategy for genuinely interchangeable behavior, Adapter for external provider APIs, Factory when construction varies, domain/application events for decoupled reactions, and explicit state transitions for lifecycle-heavy entities.

Do not use a design pattern solely for its name. Avoid trivial repository wrappers around every Eloquent model. Repositories are appropriate when they establish a meaningful persistence boundary, encapsulate complex queries, or support a justified domain abstraction.

## 5. HTTP and application boundaries

- Keep controllers thin; no complex business workflows or provider API calls inside controllers.
- Validate all external input server-side.
- Use explicit request validation, policies, and well-defined response shapes.
- Use transactions for multi-step database changes that must succeed or fail together.
- Do not trust client-provided workspace IDs, role names, prices, entitlements, or ownership claims.
- Avoid returning Eloquent models wholesale when a controlled resource/DTO is more appropriate.
- Do not expose internal exception messages, stack traces, credentials, or sensitive metadata to users.

## 6. Multi-tenancy — mandatory

The product is intended to be a multi-tenant SaaS. Tenant isolation is a security boundary, not a UI feature.

- Every tenant-owned record must have a documented ownership strategy.
- Every read, update, delete, export, search, background job, and API action must enforce tenant scope.
- Authorization must be checked on the server for every protected action.
- Never rely solely on a hidden form field, route parameter, frontend state, or a global scope as the only security control.
- Use policies and explicit tenant context; fail closed when tenant context is missing.
- Cross-tenant negative tests are mandatory for each tenant-owned feature.
- Queue jobs must carry the minimum required tenant context and revalidate that context before acting.
- Platform-admin access must be explicit, restricted, audited, and tested.

## 7. Database portability

- Use Laravel migrations, Eloquent, and the query builder for ordinary persistence operations.
- Prefer portable column types, constraints, indexes, transactions, and query constructs.
- Avoid vendor-specific SQL, implicit collation assumptions, vendor-specific enum types, and database-only JSON behavior in core business logic.
- Normalize values such as phone numbers in application logic before comparison or deduplication.
- Document any unavoidable database-specific implementation behind a clear adapter/capability boundary.
- Test migrations and important queries against MySQL and PostgreSQL in CI before declaring the relevant feature complete.
- Do not claim compatibility merely because a migration runs on MySQL.

## 8. Security baseline

- Use Laravel's supported authentication, CSRF protection, password hashing, encryption, validation, authorization, and rate-limiting facilities.
- Keep secrets out of source control, frontend bundles, logs, exceptions, fixtures, screenshots, and documentation.
- Commit `.env.example`, never `.env` or real credentials.
- Apply least privilege to database, deployment, storage, and provider credentials.
- Encrypt sensitive provider credentials at rest and restrict access to decrypted values.
- Verify third-party webhook signatures against the exact raw request body where the provider requires it.
- Make webhook processing idempotent and reject invalid signatures.
- Validate uploads by size and content/type, store private files privately, and authorize downloads.
- Escape untrusted output and treat imported data, webhook payloads, messages, and AI content as untrusted.
- Use secure cookies, HTTPS in production, appropriate security headers, and restricted CORS if cross-origin APIs are introduced.
- Never log passwords, access tokens, session cookies, full payment credentials, or unnecessary personal data.
- Define retention, export, deletion, backup, and incident-response procedures before commercial launch.
- Review dependency advisories and update supported dependencies regularly.

## 9. Queues, integrations, and reliability

When asynchronous features are introduced:

- Jobs should be safe to retry and idempotent where possible.
- Set timeouts, retry/backoff policies, failure handling, and monitoring intentionally.
- Never assume a queue alone guarantees exactly-once external delivery.
- Persist state needed for retries and reconciliation.
- Separate provider adapters from CRM domain logic.
- Apply provider rate limits and workspace-level usage limits.
- Do not perform long-running external calls inside ordinary web requests when asynchronous processing is appropriate.

## 10. Performance and scalability

- Paginate large lists; never load unbounded contacts, messages, or campaign recipients.
- Inspect query counts and prevent N+1 queries.
- Add indexes based on real filter, join, ordering, and uniqueness patterns.
- Keep transactions short and avoid external network calls inside database transactions.
- Use caching only with a defined invalidation strategy and evidence of benefit.
- Move slow or bulk work to queues.
- Stream or chunk imports/exports and large jobs.
- Add observability before scaling: structured logs, error reporting, queue health, latency, and database metrics.
- Benchmark representative workloads; do not claim high scale without measurement.

## 11. Frontend rules

- Use TypeScript and keep shared types aligned with server response contracts.
- React components handle presentation and interaction, not authorization.
- Reuse components when behavior or visual semantics are genuinely shared.
- Provide loading, empty, error, validation, and success states.
- Ensure keyboard accessibility, semantic markup, and appropriate labels.
- Do not place secrets or privileged decisions in browser code.
- Avoid premature client-side state-management libraries when Inertia props and local state suffice.

## 12. Testing and quality gates

Each feature must include tests appropriate to its behavior:

- Unit tests for meaningful domain rules and transformations.
- Feature tests for HTTP behavior, validation, authentication, authorization, and tenant boundaries.
- Integration tests for database behavior, queues, and provider adapters.
- Browser/component tests where interaction complexity warrants them.
- MySQL and PostgreSQL compatibility checks for migrations and important queries.

Before a feature is marked complete:

1. Relevant automated tests pass.
2. Formatter and static analysis pass.
3. Authorization and cross-tenant denial are tested.
4. Failure paths and duplicate/retry behavior are considered.
5. Documentation is updated.
6. No secrets or unrelated generated files are committed.

Do not weaken or delete a test simply to obtain a green build. Explain any skipped test and why it is safe.

## 13. Git and change discipline

- Make small, reviewable commits with descriptive messages.
- Do not mix unrelated refactors with feature changes.
- Keep lockfiles synchronized with dependency changes.
- Do not edit generated framework files without understanding their purpose.
- Inspect `git diff` and `git status` before committing.
- Never commit `.env`, credentials, database dumps containing personal data, or production logs.

## 14. Definition of done

A feature is done only when its acceptance criteria, backend and frontend behavior, validation, authorization, tests, relevant database portability, failure handling, documentation, and code-quality checks are complete.

**Priority order:** correctness and security → maintainability → measured performance → delivery speed.
