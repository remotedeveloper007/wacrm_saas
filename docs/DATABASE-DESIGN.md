# Database Design Rules

## Initial decision

MySQL is the local development database. PostgreSQL is a required compatibility target for core migrations and important query behavior.

## Portability rules

- Use Laravel Schema Builder, Eloquent, and query builder for ordinary persistence.
- Use conventional relational types, foreign keys, indexes, unique constraints, and explicit transaction boundaries.
- Avoid database-specific enum types, raw vendor-specific functions, implicit collation assumptions, and JSON operators in core domain behavior.
- Normalize phone numbers and other comparison-sensitive values in application logic.
- Define nullability and uniqueness intentionally; database engines can differ in collation and null behavior.
- Isolate any future engine-specific capability behind a documented adapter.
- Test migrations and key queries against both engines in CI.

## Tenant-owned records

Every tenant-owned table must have an explicit workspace ownership strategy. Add appropriate indexes for tenant-scoped queries and constraints that prevent invalid relationships. Do not create the future CRM schema during Phase 0.

## Data lifecycle

Before commercial release, document retention, user export, deletion, backup, and restore behavior. Never use real customer data in committed fixtures or test snapshots.
