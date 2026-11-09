# Architecture — Initial Decisions

## System shape

A modular monolith: one Laravel application serves Inertia/React pages and, when needed, versioned REST endpoints. Background workers and a scheduler run from the same codebase. Shared infrastructure may include MySQL, Redis, private object storage, and an external WhatsApp provider.

## Request flow

Browser → Laravel route/middleware → authentication and tenant context → Form Request validation/authorization → controller → application use case → domain rules/contracts → infrastructure adapter → database/provider → controlled response or Inertia props.

Controllers must not contain complex business workflows. External providers must not be called directly from React.

## Initial module boundaries

Introduce modules as features are built:

- Identity and Tenancy
- Contacts
- Conversations and Messaging
- WhatsApp integration
- Pipelines
- Campaigns
- Automations
- Reporting
- Billing and Entitlements
- Platform Administration

A module should own its business rules and expose a small application-facing contract where another module needs to interact with it. Avoid cyclic dependencies.

## Persistence

Use Laravel migrations, Eloquent, and query builder for normal operations. MySQL is the initial local database. PostgreSQL is a required compatibility target. Use explicit foreign keys, unique constraints, indexes, and transactions where appropriate.

Tenant-owned tables should carry an explicit workspace ownership strategy. The exact schema will be decided feature-by-feature; do not create future tables in Phase 0.

## Frontend

Use the official Laravel React starter kit. Keep page-level UI under `resources/js/pages` and shared UI under the starter kit's existing component structure. Prefer the starter kit's conventions over replacing its build system or UI libraries.

## Async and integrations

Use queues for slow or bulk work once needed. Provider adapters isolate external API details. Persist delivery and processing state. Design retries and webhook handlers to tolerate duplicate and delayed events.

## Deployment

Develop on Windows; deploy to a Linux VPS. Production must use HTTPS, production environment settings, least-privilege service accounts, monitored workers/scheduler, backups, and a documented deployment/rollback procedure. Deployment-specific configuration belongs in environment variables and operations documentation, not hard-coded source.
