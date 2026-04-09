# Adding a New Endpoint

Complete walkthrough for adding a new entity endpoint, using a **Reports** entity at `/api/reports` as the example.

## 1. Create the Migration

Create `src/main/resources/db/migration/V8__create_reports_table.sql`:

```sql
CREATE TABLE reports (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    uuid        VARCHAR(36) NOT NULL,
    title       VARCHAR(255) NOT NULL,
    status      VARCHAR(50) NOT NULL DEFAULT 'draft',
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE UNIQUE INDEX idx_reports_uuid ON reports (uuid);
```

Rules:
- Use the next available version number
- Always include `id`, `uuid`, `created_at`, `updated_at`
- Add indexes on columns you'll filter by
- Never modify an existing migration — create a new one

## 2. Create the Model

Create `src/main/java/com/enterprise/shellapi/model/Report.java`:

```java
@Data @Builder @NoArgsConstructor @AllArgsConstructor
public class Report {

    @JsonIgnore
    private Long id;        // internal only, never exposed

    private String uuid;    // public identifier
    private String title;
    private String status;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
}
```

Always annotate `id` with `@JsonIgnore`. The `uuid` is the only identifier the frontend sees.

## 3. Create the Request DTO

Create `src/main/java/com/enterprise/shellapi/dto/ReportRequest.java`:

```java
@Data @Builder @NoArgsConstructor @AllArgsConstructor
public class ReportRequest {

    @NotBlank(message = "Title is required")
    private String title;

    @NotBlank(message = "Status is required")
    private String status;
}
```

Use annotation validation for format rules. If `status` comes from a lookup table, add lookup-backed validation in the service layer instead of `@Pattern` (see [Validation](Validation)).

## 4. Add SQL Queries

Add to `src/main/resources/sql/queries.yml`:

```yaml
reports:
  findByUuid: >
    SELECT * FROM reports WHERE uuid = :uuid
  findById: >
    SELECT * FROM reports WHERE id = :id
  search: >
    SELECT uuid, title, status FROM reports ORDER BY created_at DESC
  insert: >
    INSERT INTO reports (uuid, title, status) VALUES (:uuid, :title, :status)
  update: >
    UPDATE reports SET title = :title, status = :status, updated_at = CURRENT_TIMESTAMP
    WHERE uuid = :uuid
  delete: >
    DELETE FROM reports WHERE uuid = :uuid
```

All queries use named parameters. Public-facing operations use `uuid` in the WHERE clause. Only internal operations (relation loading) use `id`.

## 5. Create the Repository

Create `src/main/java/com/enterprise/shellapi/repository/ReportRepository.java`:

```java
@Repository
@RequiredArgsConstructor
public class ReportRepository {

    private final NamedParameterJdbcTemplate jdbcTemplate;
    private final SqlQueryLoader sqlQueryLoader;

    private RowMapper<Report> rowMapper() {
        return (rs, rowNum) -> Report.builder()
                .id(rs.getLong("id"))
                .uuid(rs.getString("uuid"))
                .title(rs.getString("title"))
                .status(rs.getString("status"))
                .createdAt(rs.getTimestamp("created_at").toLocalDateTime())
                .build();
    }

    public Optional<Report> findByUuid(String uuid) {
        String sql = sqlQueryLoader.getQuery("reports", "findByUuid");
        List<Report> results = jdbcTemplate.query(sql,
                new MapSqlParameterSource("uuid", uuid), rowMapper());
        return results.isEmpty() ? Optional.empty() : Optional.of(results.get(0));
    }

    public Long insert(Report report) {
        String sql = sqlQueryLoader.getQuery("reports", "insert");
        MapSqlParameterSource params = new MapSqlParameterSource()
                .addValue("uuid", UUID.randomUUID().toString())
                .addValue("title", report.getTitle())
                .addValue("status", report.getStatus());
        KeyHolder keyHolder = new GeneratedKeyHolder();
        jdbcTemplate.update(sql, params, keyHolder, new String[]{"id"});
        return keyHolder.getKey().longValue();
    }

    // update(), delete() follow the same pattern...
}
```

Key patterns:
- UUID generation happens in the repository on insert
- Row mapper is an instance method (not static) if it needs injected dependencies
- Return `Optional<T>` for single-entity lookups

## 6. Create the Service

Create `src/main/java/com/enterprise/shellapi/service/ReportService.java`:

```java
@Service
@RequiredArgsConstructor
public class ReportService {

    private final ReportRepository reportRepository;

    public Report findByUuid(String uuid) {
        return reportRepository.findByUuid(uuid)
                .orElseThrow(() -> new RecordNotFoundException(uuid));
    }

    @Transactional
    public Report create(ReportRequest request) {
        Report report = Report.builder()
                .title(request.getTitle())
                .status(request.getStatus())
                .build();
        Long id = reportRepository.insert(report);
        return reportRepository.findById(id)
                .orElseThrow(() -> new IllegalStateException("Report not found after insert"));
    }

    // update(), delete() follow the same pattern...
}
```

Key patterns:
- `@Transactional` on all write methods
- Throw `RecordNotFoundException` for missing entities (handled by `GlobalExceptionHandler`)
- Map DTO → model in the service, not the controller

## 7. Create the Controller

Create `src/main/java/com/enterprise/shellapi/controller/ReportController.java`:

```java
@RestController
@RequestMapping("/api/reports")
@RequiredArgsConstructor
public class ReportController {

    private final ReportService reportService;

    @GetMapping("/{uuid}")
    public ResponseEntity<Report> findByUuid(@PathVariable String uuid) {
        return ResponseEntity.ok(reportService.findByUuid(uuid));
    }

    @PostMapping
    public ResponseEntity<Report> create(@Valid @RequestBody ReportRequest request) {
        Report created = reportService.create(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    // update(), delete() follow the same pattern...
}
```

Always use `@Valid` on `@RequestBody` to trigger annotation validation.

## 8. Write Tests

Write tests at all three layers:

### Controller Test (`@WebMvcTest`)

Mock the service, test HTTP behavior:

```java
@WebMvcTest(controllers = ReportController.class, ...)
@Import(GlobalExceptionHandler.class)
class ReportControllerTest {

    @MockitoBean
    private ReportService reportService;

    @Test
    void findByUuid_returnsReport() throws Exception {
        when(reportService.findByUuid("some-uuid")).thenReturn(report);
        mockMvc.perform(get("/api/reports/some-uuid"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.uuid").value("some-uuid"))
                .andExpect(jsonPath("$.id").doesNotExist());
    }
}
```

### Service Test (Mockito)

Mock the repository, test business logic:

```java
@ExtendWith(MockitoExtension.class)
class ReportServiceTest {

    @Mock private ReportRepository reportRepository;
    @InjectMocks private ReportService reportService;

    @Test
    void findByUuid_notFound_throwsException() {
        when(reportRepository.findByUuid("bad")).thenReturn(Optional.empty());
        assertThatThrownBy(() -> reportService.findByUuid("bad"))
                .isInstanceOf(RecordNotFoundException.class);
    }
}
```

### Repository Test (`@JdbcTest`)

Real SQL against H2:

```java
@JdbcTest
@ActiveProfiles("test")
@Import(SqlQueryLoader.class)
class ReportRepositoryTest {

    @Autowired private NamedParameterJdbcTemplate jdbcTemplate;
    @Autowired private SqlQueryLoader sqlQueryLoader;

    @Test
    void insert_createsReportWithUuid() {
        Long id = reportRepository.insert(report);
        assertThat(id).isPositive();
        // verify UUID was generated, etc.
    }
}
```

## Checklist

- [ ] Migration file: `V{n}__create_reports_table.sql`
- [ ] Model: `Report.java` with `@JsonIgnore` on `id`
- [ ] DTO: `ReportRequest.java` with validation annotations
- [ ] SQL: queries added to `queries.yml`
- [ ] Repository: `ReportRepository.java`
- [ ] Service: `ReportService.java` with `@Transactional`
- [ ] Controller: `ReportController.java` with `@Valid`
- [ ] Tests: controller, service, and repository test classes
- [ ] Verify: `./gradlew test` passes
