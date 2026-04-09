# App Architecture

## Project Structure

```
com.enterprise.shellapi
├── controller/     — REST endpoints, HTTP binding, request validation (@Valid)
├── service/        — Business logic, orchestration, lookup validation
├── repository/     — Data access via NamedParameterJdbcTemplate
├── model/          — Domain objects (Record, PersonalInfo, WorkInfo, Preferences, etc.)
├── dto/            — Request/response objects with validation annotations
├── config/         — SecurityConfig, CorsConfig, JwtConfig, OpenApiConfig
├── exception/      — GlobalExceptionHandler, RecordNotFoundException, ValidationException
├── filter/         — OktaJwtAuthenticationFilter
└── util/           — SqlQueryLoader
```

Resources:
```
src/main/resources/
├── sql/queries.yml              — All SQL queries (externalized)
├── db/migration/V1..V7__*.sql   — Flyway migrations
├── application.yml              — Shared config
├── application-local.yml        — Local MySQL config
└── application-test.yml         — H2 test config
```

## Layer Responsibilities

### Controllers

Controllers handle HTTP concerns only — parameter binding, status codes, and triggering `@Valid` annotation checks. They delegate everything else to the service.

```java
@PostMapping
public ResponseEntity<Record> create(@Valid @RequestBody RecordRequest request) {
    Record created = recordService.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(created);
}
```

A controller method should never contain business logic, SQL, or direct repository calls.

### Services

Services own business logic and orchestration. They coordinate between repositories, run lookup-backed validation, and manage transactions.

```java
@Transactional
public Record create(RecordRequest request) {
    validator.validate(request);          // lookup validation
    Record record = mapToRecord(request); // DTO → model
    Long id = recordRepository.insert(record);
    saveRelations(id, request);           // child entities
    // ... load and return
}
```

Key patterns:
- `@Transactional` on write operations (create, update, delete)
- Lookup validation via `RecordRequestValidator` before any DB writes
- DTO-to-model mapping happens here, not in the controller
- Relation loading (emergency contacts, certifications) after insert/update

### Repositories

Repositories handle data access only. They load SQL from `queries.yml`, bind parameters, and map result sets to model objects.

```java
public Optional<Record> findByUuid(String uuid) {
    String sql = sqlQueryLoader.getQuery("records", "findByUuid");
    MapSqlParameterSource params = new MapSqlParameterSource("uuid", uuid);
    List<Record> results = jdbcTemplate.query(sql, params, rowMapper());
    return results.isEmpty() ? Optional.empty() : Optional.of(results.get(0));
}
```

Repositories never contain business rules, HTTP logic, or validation.

## SQL Externalization

All SQL lives in `src/main/resources/sql/queries.yml`, organized by entity:

```yaml
records:
  search: >
    SELECT uuid, name, address, department, status FROM records
    WHERE (:name IS NULL OR LOWER(name) LIKE LOWER(CONCAT('%', :name, '%')))
    ...
  findByUuid: >
    SELECT * FROM records WHERE uuid = :uuid
  insert: >
    INSERT INTO records (uuid, name, email, ...) VALUES (:uuid, :name, :email, ...)

emergencyContacts:
  findByRecordId: >
    SELECT * FROM emergency_contacts WHERE record_id = :recordId
```

`SqlQueryLoader` reads this file at startup and exposes queries by category and name:

```java
String sql = sqlQueryLoader.getQuery("records", "findByUuid");
```

**Why externalize SQL?**
- SQL is readable as SQL, not buried in Java string concatenation
- DBAs and developers can review all queries in one file
- Easy to search for which queries touch a given table or column
- Named parameters (`:uuid`, `:name`) used everywhere with `NamedParameterJdbcTemplate`

## Database Migrations

Schema changes use **Flyway** with versioned migration files in `src/main/resources/db/migration/`.

| Version | Description |
|---------|-------------|
| V1 | Create records table |
| V2 | Create emergency contacts table |
| V3 | Create certifications table |
| V4 | Create lookup tables (departments, statuses, etc.) |
| V5 | Seed lookup and sample record data |
| V6 | Add `updated_at` column and indexes |
| V7 | Add UUID surrogate keys to records |

Rules:
- Migrations run automatically on startup in version order
- **Never modify a migration after it has been applied** — create a new one
- File naming: `V{next_number}__{description}.sql` (double underscore)
- MySQL for production/local, H2 with `MODE=MYSQL` for tests

## Spring Profiles

| Profile | Database | Config file | Use case |
|---------|----------|-------------|----------|
| `local` | MySQL localhost:3306 | `application-local.yml` | Local development |
| `test` | H2 in-memory | `application-test.yml` | Automated tests |
| `prod` | MySQL (env vars) | `application.yml` | Production |
