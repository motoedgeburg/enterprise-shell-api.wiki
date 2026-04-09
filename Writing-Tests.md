# Writing Tests

## Testing Framework

- **JUnit 5** — test runner
- **Mockito** — mocking (service and controller tests)
- **AssertJ** — fluent assertions (`assertThat(...).isEqualTo(...)`)
- **Spring Test** — `MockMvc` for controllers, `@JdbcTest` for repositories
- **H2** — in-memory database for repository tests (runs Flyway migrations)
- **JaCoCo** — coverage reports at `build/reports/jacoco/test/html/index.html`

## Test Organization

Tests mirror the source structure and cover all three layers:

```
src/test/java/com/enterprise/shellapi/
├── controller/
│   ├── RecordControllerTest.java     — @WebMvcTest, mocks service
│   └── LookupControllerTest.java
├── service/
│   ├── RecordServiceTest.java        — Mockito, mocks repository
│   └── RecordRequestValidatorTest.java
└── repository/
    └── RecordRepositoryTest.java     — @JdbcTest, real SQL on H2
```

## Controller Tests (`@WebMvcTest`)

Controller tests verify HTTP behavior — status codes, JSON structure, validation error responses. The service is mocked.

### Setup

```java
@WebMvcTest(controllers = RecordController.class,
        excludeAutoConfiguration = {SecurityAutoConfiguration.class,
                SecurityFilterAutoConfiguration.class},
        excludeFilters = @ComponentScan.Filter(type = FilterType.ASSIGNABLE_TYPE,
                classes = {SecurityConfig.class, OktaJwtAuthenticationFilter.class,
                        JwtConfig.class, CorsConfig.class}))
@Import(GlobalExceptionHandler.class)
class RecordControllerTest {

    @Autowired private MockMvc mockMvc;
    @Autowired private ObjectMapper objectMapper;
    @MockitoBean private RecordService recordService;
```

Security is excluded so tests focus on controller logic, not auth. `GlobalExceptionHandler` is imported so error responses match production behavior.

### What to Test

**Happy paths** — correct status codes and JSON shape:

```java
@Test
void create_validRequest_returns201() throws Exception {
    when(recordService.create(any())).thenReturn(created);

    mockMvc.perform(post("/api/records")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.uuid").value(TEST_UUID))
            .andExpect(jsonPath("$.id").doesNotExist());  // id must never appear
}
```

**Annotation validation errors** — confirm 400 and error shape:

```java
@Test
void create_invalidEmail_returns400() throws Exception {
    RecordRequest request = RecordRequest.builder()
            .personalInfo(PersonalInfoRequest.builder()
                    .name("Test").email("not-an-email").build())
            .workInfo(validWorkInfo())
            .build();

    mockMvc.perform(post("/api/records")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.errors").isArray());
}
```

**Service exceptions** — confirm 404/400 propagation:

```java
@Test
void create_invalidLookupValue_returns400() throws Exception {
    when(recordService.create(any()))
            .thenThrow(new ValidationException(List.of(
                    ErrorResponse.FieldError.builder()
                            .field("workInfo.department")
                            .message("Must be one of: Engineering, Product")
                            .build())));

    mockMvc.perform(post("/api/records") ...)
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.errors[0].field").value("workInfo.department"));
}
```

### What NOT to Test Here

- Business logic (that's the service test)
- SQL correctness (that's the repository test)
- Authentication (excluded intentionally)

## Service Tests (Mockito)

Service tests verify business logic — orchestration, error handling, correct method calls. Repositories are mocked.

### Setup

```java
@ExtendWith(MockitoExtension.class)
class RecordServiceTest {

    @Mock private RecordRepository recordRepository;
    @Mock private EmergencyContactRepository emergencyContactRepository;
    @Mock private CertificationRepository certificationRepository;
    @Mock private RecordRequestValidator validator;
    @InjectMocks private RecordService recordService;
```

The validator is mocked — its void `validate()` does nothing by default, so valid-request tests pass without stubbing lookups.

### What to Test

- **Method calls** — verify the right repository methods are called with the right arguments
- **Not-found handling** — confirm exceptions are thrown for missing entities
- **Return values** — confirm the service returns what the repository provides

```java
@Test
void create_savesRecordAndRelations() {
    when(recordRepository.insert(any())).thenReturn(5L);
    when(recordRepository.findById(5L)).thenReturn(Optional.of(saved));
    when(emergencyContactRepository.findByRecordId(5L)).thenReturn(Collections.emptyList());
    when(certificationRepository.findByRecordId(5L)).thenReturn(Collections.emptyList());

    Record result = recordService.create(request);

    assertThat(result.getUuid()).isEqualTo(TEST_UUID);
    verify(recordRepository).insert(any(Record.class));
}
```

## Validator Tests (Mockito)

`RecordRequestValidatorTest` tests lookup validation in isolation — mock the `LookupRepository`, verify correct errors are reported.

```java
@Test
void invalidDepartment_throwsWithField() {
    when(lookupRepository.findDepartments()).thenReturn(List.of("Engineering", "Product"));
    when(lookupRepository.findStatuses()).thenReturn(List.of("active", "inactive"));
    when(lookupRepository.findEmploymentTypes()).thenReturn(List.of("full-time"));

    RecordRequest request = requestWithDepartment("InvalidDept");

    assertThatThrownBy(() -> validator.validate(request))
            .isInstanceOf(ValidationException.class)
            .satisfies(ex -> {
                ValidationException ve = (ValidationException) ex;
                assertThat(ve.getFieldErrors().get(0).getField()).isEqualTo("workInfo.department");
            });
}
```

Test that multiple errors are collected (not just the first one):

```java
@Test
void multipleErrors_reportsAll() {
    // department, status, and employmentType all invalid
    assertThatThrownBy(() -> validator.validate(request))
            .satisfies(ex -> assertThat(((ValidationException) ex).getFieldErrors()).hasSize(3));
}
```

## Repository Tests (`@JdbcTest`)

Repository tests run real SQL against an H2 in-memory database. Flyway migrations execute automatically, creating the same schema as production.

### Setup

```java
@JdbcTest
@ActiveProfiles("test")
@Import(SqlQueryLoader.class)
class RecordRepositoryTest {

    @Autowired private NamedParameterJdbcTemplate jdbcTemplate;
    @Autowired private SqlQueryLoader sqlQueryLoader;
    private RecordRepository recordRepository;

    @BeforeEach
    void setUp() {
        recordRepository = new RecordRepository(jdbcTemplate, sqlQueryLoader);
    }
```

### What to Test

- **Search filters** — verify WHERE clauses work correctly
- **Insert + retrieve** — confirm data round-trips through the database
- **UUID generation** — verify insert creates a non-null UUID
- **Update/delete by UUID** — confirm UUID-based operations work
- **Edge cases** — non-existent UUID returns empty, etc.

```java
@Test
void search_byDepartment_filtersCorrectly() {
    List<RecordSummary> results = recordRepository.search(null, null, "Engineering", null, null);
    assertThat(results).allSatisfy(r ->
            assertThat(r.getDepartment()).isEqualTo("Engineering"));
}

@Test
void insert_createsNewRecordWithUuid() {
    Long id = recordRepository.insert(record);
    assertThat(id).isPositive();
    Optional<Record> saved = recordRepository.findById(id);
    assertThat(saved.get().getUuid()).isNotNull().isNotBlank();
}
```

### H2 Compatibility

Tests use H2 with `MODE=MYSQL` to match MySQL behavior. Most SQL works identically. If you hit compatibility issues, check the H2 docs for MySQL mode differences.

## Running Tests

```bash
./gradlew test
```

Coverage report: `build/reports/jacoco/test/html/index.html`

## Testing Best Practices

**Do:**
- Test observable behavior — HTTP responses, return values, exceptions
- Test error paths — not-found, validation failures, edge cases
- Use `assertThat` from AssertJ for readable assertions
- Verify `$.id` `doesNotExist()` in controller tests (ensure internal ID is never leaked)
- Keep test data builders (`buildRecord()`, `buildRequest()`) as helper methods in the test class

**Don't:**
- Test private methods directly
- Test framework behavior (e.g., does Spring deserialize JSON?)
- Duplicate the same assertion across layers — controller tests check HTTP shape, service tests check logic, repository tests check SQL
- Mock what you're testing — only mock dependencies
