# Implementation Roadmap

## Phase 0 — Foundation

- [ ] Create Laravel 13 application using official React starter kit.
- [ ] Configure MySQL locally and verify baseline migrations.
- [ ] Add constitution, quick context, Copilot instructions, architecture, security and database rules.
- [ ] Add CI checks for tests, formatting, and static analysis.
- [ ] Record initial setup commands and verification results.
- [ ] Stop after a reproducible baseline; no CRM features yet.

## Phase 1 — Identity and tenancy

- Registration/login, verification, password reset, session security.
- Workspaces, membership, invitations, roles/permissions.
- Explicit tenant context, policies and cross-tenant negative tests.

## Phase 2 — Contacts

- Contacts, normalized phone numbers, tags, custom fields.
- Search, pagination, imports, deduplication, export permissions.

## Phase 3 — WhatsApp integration foundation

- Account configuration, encrypted credentials, webhook verification.
- Idempotent event intake, message/status persistence, retries.

## Phase 4 — Shared inbox

- Conversation timeline, assignment, notes, status, sending and delivery indicators.

## Phase 5 — Pipelines

- Pipelines, stages, deals, activity history, Kanban and reports.

## Phase 6 — Templates and campaigns

- Template sync, consent/opt-out handling, throttled queues, delivery metrics.

## Phase 7 — Automations

- Triggers, conditions, delayed steps, retries, versioning and execution history.

## Phase 8 — AI

- Provider adapter, drafts, human handoff, usage controls and untrusted-content safeguards.

## Phase 9 — Reporting and public API

- Metrics, versioned API, scoped credentials, outbound webhooks and logs.

## Phase 10 — Monetization

- Plans, subscriptions, entitlements, usage metering, quotas, billing events.

## Phase 11 — Production hardening

- Load/security testing, monitoring, backups/restore drills, deployment automation and operational runbooks.

## Phase exit criteria

Every phase must have acceptance criteria, tests, authorization/tenant-isolation checks where relevant, failure-path handling, updated documentation, and a reviewed diff. Do not start the next phase until the current phase's exit criteria are met.
