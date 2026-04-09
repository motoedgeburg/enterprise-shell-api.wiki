# Data Flow

## Request Lifecycle

Every API request flows through the same layers in order:

```
Client Request
  → OktaJwtAuthenticationFilter (auth check)
    → RecordController (HTTP binding, @Valid)
      → RecordService (business logic, lookup validation)
        → RecordRepository (SQL via queries.yml)
          → Database
```

Errors at any layer short-circuit the flow and return immediately via `GlobalExceptionHandler`.

## Example: Create a Record (`POST /api/records`)

### 1. Authentication Filter

`OktaJwtAuthenticationFilter` intercepts the request, extracts the `Authorization: Bearer <token>` header, validates the JWT signature against cached JWKS keys, and sets the authentication in `SecurityContextHolder`. If the token is missing or invalid, a 401 response is returned immediately.

### 2. Controller Layer

```java
@PostMapping
public ResponseEntity<Record> create(@Valid @RequestBody RecordRequest request) {
    Record created = recordService.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(created);
}
```

Spring deserializes the JSON body into `RecordRequest` and runs annotation validation (`@NotBlank`, `@Email`, `@Pattern`, `@Size`, `@Past`). If any annotation rule fails, `MethodArgumentNotValidException` is thrown — the controller method body never executes.

### 3. Service Layer

```java
@Transactional
public Record create(RecordRequest request) {
    validator.validate(request);   // (a) lookup validation
    Record record = mapToRecord(request);  // (b) DTO → model
    Long id = recordRepository.insert(record);  // (c) insert
    saveRelations(id, request);    // (d) child entities
    Record saved = recordRepository.findById(id) ...;  // (e) reload
    loadRelations(saved);          // (f) attach children
    return saved;
}
```

Step by step:
- **(a)** `RecordRequestValidator` checks department, status, employmentType, accessLevel, and relationship against the lookup tables. If any value is invalid, `ValidationException` is thrown with field-level errors.
- **(b)** The DTO is mapped to a domain `Record` object. Default values are applied (e.g., `status` defaults to "active", `accessLevel` to "standard").
- **(c)** `RecordRepository.insert()` generates a UUID, executes the INSERT, and returns the auto-generated numeric ID.
- **(d)** Emergency contacts and certifications are saved as child rows linked by the record's internal ID.
- **(e-f)** The saved record is reloaded with relations attached, then returned.

The entire method runs in a single transaction — if any step fails, everything rolls back.

### 4. Repository Layer

```java
public Long insert(Record record) {
    String sql = sqlQueryLoader.getQuery("records", "insert");
    MapSqlParameterSource params = buildParams(record);
    params.addValue("uuid", UUID.randomUUID().toString());
    KeyHolder keyHolder = new GeneratedKeyHolder();
    jdbcTemplate.update(sql, params, keyHolder, new String[]{"id"});
    return keyHolder.getKey().longValue();
}
```

The repository loads the SQL from `queries.yml`, binds named parameters, executes, and returns the generated key. UUID generation happens here — the service never sees or manages UUIDs.

### 5. Response

The `Record` object is serialized to JSON. The `@JsonIgnore` annotation on the `id` field ensures the internal numeric ID is never included. The response includes `uuid` as the only identifier.

## Example: Search Records (`GET /api/records`)

The search flow is simpler — it bypasses relation loading entirely:

```
Controller (optional filter params)
  → Service (blankToNull conversion, delegates to repo)
    → Repository (lightweight query → List<RecordSummary>)
```

The search query selects only 5 columns (`uuid, name, address, department, status`) and maps directly to `RecordSummary` DTOs. No relation loading, no full model hydration.

## Error Flow

All exceptions are handled by `GlobalExceptionHandler`, producing a consistent JSON shape:

| Exception | HTTP Status | When |
|-----------|-------------|------|
| `MethodArgumentNotValidException` | 400 | Annotation validation fails (`@NotBlank`, `@Email`, etc.) |
| `ValidationException` | 400 | Lookup validation fails (invalid department, status, etc.) |
| `RecordNotFoundException` | 404 | UUID not found in database |
| `Exception` (catch-all) | 500 | Unexpected errors |

Both 400 responses include an `errors[]` array with `field` and `message` for each violation.

## Child Entity Sync (Update)

When updating a record, child entities use an upsert strategy:

1. Items with an `id` → UPDATE existing row
2. Items without an `id` → INSERT new row
3. Items missing from the array → DELETE (removed)

This happens via `syncEmergencyContacts()` and `syncCertifications()` in the service, which collect the IDs to keep and delete the rest.
