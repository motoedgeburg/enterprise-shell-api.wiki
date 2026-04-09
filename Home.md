# Enterprise Shell API — Developer Wiki

Reference guide for developers covering project architecture, internal mechanics, and development procedures — from adding endpoints to writing tests.

## Pages

- [App Architecture](App-Architecture) — project structure, layer responsibilities, SQL externalization, database migrations
- [Data Flow](Data-Flow) — request lifecycle through controller, service, and repository layers
- [Auth Flow](Auth-Flow) — Okta JWT validation, JWKS caching, protected vs public endpoints
- [Adding a New Endpoint](Adding-a-New-Endpoint) — complete walkthrough: migration, model, DTO, SQL, repository, service, controller, tests
- [Validation](Validation) — annotation-based format rules vs lookup-backed database validation
- [Writing Tests](Writing-Tests) — test structure, patterns for each layer, what to test and what not to

## Core Principles

This API follows a strict **layered architecture**. Each layer has one job:

| Layer | Responsibility | Never does |
|-------|---------------|------------|
| Controller | HTTP binding (params, status codes, `@Valid`) | Business logic, SQL |
| Service | Business logic, orchestration, validation | HTTP concerns, direct SQL |
| Repository | Data access via `NamedParameterJdbcTemplate` | Business rules, HTTP |

**SQL is externalized** — all queries live in `src/main/resources/sql/queries.yml`, not as string literals in Java code. Repositories load them via `SqlQueryLoader`.

**UUIDs are the public identity** — the internal numeric `id` is never exposed in API responses. All endpoints use `{uuid}` as the path variable. Child entities (emergency contacts, certifications) keep their numeric IDs since they are not independently addressable.

**Lookups drive validation** — enum-like fields (department, status, employment type, access level, relationship) are validated against the database, not hardcoded values. Adding a new department is a database INSERT, not a code change.
