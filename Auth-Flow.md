# Auth Flow

## Overview

The API uses **Okta JWT validation with local JWKS signature verification**. There are no sessions — every request is stateless and must include a valid Bearer token.

## How It Works

```
Client sends: Authorization: Bearer <jwt>
  → OktaJwtAuthenticationFilter
    → Extract token from header
    → Fetch signing keys from Okta JWKS endpoint (cached 1 hour)
    → Validate JWT signature locally using RSA public key
    → Extract claims (email, groups)
    → Set SecurityContext
  → Request proceeds to controller
```

### Token Validation (Step by Step)

1. `OktaJwtAuthenticationFilter` extends `OncePerRequestFilter` — runs on every request
2. Extracts the `Authorization: Bearer <token>` header
3. Decodes the JWT header to get the key ID (`kid`)
4. Fetches public keys from `{okta.issuer}/v1/keys` — cached in memory for 1 hour to avoid per-request network calls
5. Matches the `kid` to the correct RSA public key
6. Validates the JWT signature using `io.jsonwebtoken` (jjwt library)
7. Extracts user claims: `sub` (email) and `groups`
8. Creates a `UsernamePasswordAuthenticationToken` and sets it in `SecurityContextHolder`

### On Failure

If the token is missing, expired, or has an invalid signature, the filter writes a 401 JSON response directly:

```json
{
  "error": "Unauthorized",
  "message": "Invalid or missing token"
}
```

The request never reaches the controller.

## Security Configuration

`SecurityConfig` defines the filter chain:

```java
http
    .cors(cors -> cors.configurationSource(corsConfigurationSource))
    .csrf(AbstractHttpConfigurer::disable)              // stateless API, no CSRF needed
    .sessionManagement(session ->
        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
    .authorizeHttpRequests(auth -> auth
        .requestMatchers(
            "/actuator/health",
            "/swagger-ui.html", "/swagger-ui/**",
            "/v3/api-docs/**"
        ).permitAll()
        .anyRequest().authenticated()
    )
    .addFilterBefore(oktaJwtAuthenticationFilter,
        UsernamePasswordAuthenticationFilter.class);
```

### Public Endpoints (No Auth Required)

| Path | Purpose |
|------|---------|
| `GET /actuator/health` | Health check for load balancers |
| `GET /swagger-ui.html`, `/swagger-ui/**` | Swagger UI |
| `GET /v3/api-docs/**` | OpenAPI spec |

Everything else requires a valid JWT.

## JWKS Key Caching

The filter caches public keys from Okta's JWKS endpoint for **1 hour**. This means:
- First request after startup makes a network call to Okta
- Subsequent requests validate signatures locally with zero network overhead
- Keys are refreshed every hour to pick up rotations
- If a `kid` is not found in the cache, a fresh fetch is attempted

## Configuration

Set via environment variables or profile YAML:

```yaml
okta:
  issuer: https://your-domain.okta.com/oauth2/default
  client-id: your-client-id
```

Environment variables: `OKTA_ISSUER`, `OKTA_CLIENT_ID`.

## CORS

`CorsConfig` allows the frontend origin to make cross-origin requests. Configured via `cors.allowed-origin` in the profile YAML. All standard methods and headers are permitted.

## Relationship to the Frontend

The frontend (enterprise-shell) obtains tokens from Okta via the authorization code flow. The API never issues tokens — it only validates them. The frontend's Axios interceptor attaches the Bearer token to every API request automatically.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| 401 on every request | Is `OKTA_ISSUER` set correctly? Does it match the frontend's issuer? |
| 401 after working fine | Token may have expired. Check `exp` claim. JWKS cache refreshes hourly. |
| CORS errors in browser | Check `cors.allowed-origin` matches the frontend URL exactly |
| Swagger UI returns 401 | Swagger paths should be in the `permitAll()` list — verify `SecurityConfig` |
