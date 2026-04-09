# Validation

## Two Validation Layers

This project uses two complementary validation strategies:

| Layer | What it validates | Where it runs | Backed by |
|-------|------------------|---------------|-----------|
| **Annotation validation** | Data format rules (email format, phone pattern, string length, date constraints) | Controller layer via `@Valid` | Jakarta Bean Validation annotations on DTOs |
| **Lookup validation** | Enum-like values that come from the database (department, status, employment type, access level, relationship) | Service layer via `RecordRequestValidator` | `LookupRepository` queries against lookup tables |

### Why Two Layers?

**Annotation validation** is for rules that never change:
- An email is always `user@domain.tld`
- A phone is always `(NNN) NNN-NNNN`
- A bio is always max 500 characters

These are intrinsic to the data format. They belong on the DTO as annotations.

**Lookup validation** is for rules that depend on database state:
- Valid departments come from the `departments` table
- Valid statuses come from the `statuses` table

If you hardcode `"Engineering|Product|Design"` in a `@Pattern` annotation, adding a new department requires a code change and redeploy. With lookup validation, adding a department is a database INSERT.

## Annotation Validation (DTOs)

### PersonalInfoRequest

| Field | Annotations | Rule |
|-------|------------|------|
| `name` | `@NotBlank` | Required |
| `email` | `@NotBlank`, `@Email` | Required, valid email format |
| `phone` | `@Pattern("\\(\\d{3}\\) \\d{3}-\\d{4}")` | Optional, US format `(NNN) NNN-NNNN` |
| `address` | `@Size(min = 5)` | Optional, minimum 5 characters |
| `dateOfBirth` | `@Past` | Optional, must be a past date |
| `ssn` | `@Pattern("\\d{3}-\\d{2}-\\d{4}")` | Optional, format `NNN-NN-NNNN` |
| `bio` | `@Size(max = 500)` | Optional, max 500 characters |

### WorkInfoRequest

| Field | Annotations | Rule |
|-------|------------|------|
| `jobTitle` | `@NotBlank` | Required |
| `department` | `@NotBlank` | Required (value validated by lookup) |
| `status` | `@NotBlank` | Required (value validated by lookup) |
| `startDate` | `@Past` | Optional, must be a past date |
| `employmentType` | `@NotBlank` | Required (value validated by lookup) |
| `manager` | — | Optional, no validation |

### PreferencesRequest

| Field | Annotations | Rule |
|-------|------------|------|
| `accessLevel` | `@NotBlank` | Required (value validated by lookup) |
| `notes` | `@Size(max = 1000)` | Optional, max 1000 characters |
| `remoteEligible` | — | Optional boolean |
| `notificationsEnabled` | — | Optional boolean |
| `notificationChannels` | — | Optional string array |

### EmergencyContactRequest

| Field | Annotations | Rule |
|-------|------------|------|
| `name` | `@NotBlank` | Required |
| `relationship` | `@NotBlank` | Required (value validated by lookup) |
| `phone` | — | Optional |
| `email` | — | Optional |

### CertificationRequest

| Field | Annotations | Rule |
|-------|------------|------|
| `name` | `@NotBlank` | Required |
| `issuingBody` | `@NotBlank` | Required |
| `issueDate` | `@NotNull` | Required |
| `expiryDate` | — | Optional |
| `credentialId` | — | Optional |

## Lookup Validation (RecordRequestValidator)

`RecordRequestValidator` is a Spring `@Component` that checks values against the database:

```java
@Component
@RequiredArgsConstructor
public class RecordRequestValidator {

    private final LookupRepository lookupRepository;

    public void validate(RecordRequest request) {
        List<ErrorResponse.FieldError> errors = new ArrayList<>();

        validateLookup(errors, "workInfo.department",
                request.getWorkInfo().getDepartment(), lookupRepository.findDepartments());
        validateLookup(errors, "workInfo.status",
                request.getWorkInfo().getStatus(), lookupRepository.findStatuses());
        // ... accessLevel, employmentType, relationship

        if (!errors.isEmpty()) {
            throw new ValidationException(errors);
        }
    }
}
```

Key behaviors:
- **Collects all errors** before throwing — the client sees every invalid field at once, not one at a time
- **Uses the same error shape** as annotation validation (`field` + `message`)
- **Checks against live data** — no hardcoded lists
- **Called by the service** before create and update operations

### Adding a New Lookup-Validated Field

1. Add the lookup query to `queries.yml` under the `lookups:` section
2. Add the finder method to `LookupRepository`
3. Add the `validateLookup()` call to `RecordRequestValidator`
4. No annotation changes needed on the DTO

## Error Response Format

Both validation layers produce the same JSON shape:

```json
{
  "message": "Validation failed",
  "status": 400,
  "timestamp": "2024-01-15T10:30:00",
  "errors": [
    { "field": "personalInfo.name", "message": "Name is required" },
    { "field": "workInfo.department", "message": "Must be one of: Engineering, Product, Design, Marketing, Sales, Operations, HR" }
  ]
}
```

The `errors` array includes entries from both annotation and lookup validation when applicable.

## Execution Order

```
Request arrives
  → @Valid annotation check (controller layer)
    ✗ fails → 400 with annotation errors (request body never reaches service)
    ✓ passes →
      → validator.validate() lookup check (service layer)
        ✗ fails → 400 with lookup errors
        ✓ passes → proceed with business logic
```

Annotation validation runs first and is cheaper (no DB calls). Lookup validation only runs if the request is structurally valid.
