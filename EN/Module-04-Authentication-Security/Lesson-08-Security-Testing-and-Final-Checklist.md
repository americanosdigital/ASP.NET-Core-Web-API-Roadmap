# Module 04 — Authentication and Security
# Lesson 08 — Security Testing and Final Checklist

## Learning objectives
Validate the security controls from this module: public and protected routes, JWT validation, permissions, login, refresh-token renewal, and safe error handling.

## Why test API security?
An API may work in normal scenarios and still allow access without a token, expose another user's data, accept expired tokens, permit unauthorized actions, reuse revoked refresh tokens, or reveal internal details in errors. Automated tests help detect these issues before release.

## HTTP 401 vs. 403
- `401 Unauthorized`: the request has no valid authentication (missing, malformed, expired, or invalid token).
- `403 Forbidden`: the identity is authenticated but lacks permission, such as a user without the required `Admin` role.

| Scenario | Expected response |
|---|---|
| No token | 401 |
| Invalid token | 401 |
| Expired token | 401 |
| Valid token without permission | 403 |
| Valid token with permission | 200 or the endpoint's expected status |

Exact behavior depends on the API's authentication and authorization configuration.

## Protected endpoint example

```csharp
[ApiController]
[Route("api/security")]
public class SecurityController : ControllerBase
{
    [AllowAnonymous]
    [HttpGet("public")]
    public IActionResult PublicEndpoint() => Ok("Public endpoint");

    [Authorize]
    [HttpGet("profile")]
    public IActionResult Profile() => Ok("Authenticated user");

    [Authorize(Roles = "Admin")]
    [HttpGet("admin")]
    public IActionResult Admin() => Ok("Administrator endpoint");
}
```

```mermaid
flowchart TD
  A[HTTP request] --> B{Valid token?}
  B -->|No| C[401 Unauthorized]
  B -->|Yes| D{Has required permission?}
  D -->|No| E[403 Forbidden]
  D -->|Yes| F[Execute endpoint]
```

## Essential test scenarios
1. Public endpoint works without a token.
2. Protected endpoint returns 401 without a token.
3. Invalid and expired tokens are rejected.
4. A valid user token can access the profile endpoint.
5. A user without the required role/policy receives 403.
6. An authorized administrator can access the restricted endpoint.
7. Login rejects invalid credentials without revealing whether a username exists.
8. Refresh-token rotation rejects reuse of the previous token.
9. Logout/revocation prevents further refresh with the revoked token.
10. Error responses and logs do not expose secrets or stack traces.

## Integration testing with WebApplicationFactory
Use `Microsoft.AspNetCore.Mvc.Testing` and xUnit to host the API in memory. A minimal starting point:

```csharp
public class SecurityApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public SecurityApiTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task Protected_endpoint_without_token_returns_401()
    {
        var response = await _client.GetAsync("/api/security/profile");
        Assert.Equal(HttpStatusCode.Unauthorized, response.StatusCode);
    }
}
```

This is a starting point, not a complete security test suite. Configure test authentication or create disposable signed tokens for authorized/forbidden scenarios. Use isolated test data and avoid depending on production services or credentials. Refresh-token reuse tests require a testable persistence layer and deterministic cleanup.

## Practical exercise
Create integration tests for the public, authenticated, and administrator endpoints. Add tests for expired JWTs, invalid credentials, refresh-token rotation, and revocation. Verify that no secret appears in captured logs or error responses.

## Final security checklist
- Passwords are hashed with a suitable password-hashing implementation.
- JWT signature, issuer, audience, and lifetime are validated.
- Access tokens have a limited lifetime.
- Refresh tokens are random, stored as hashes, rotated, and revocable.
- Authorization is enforced on the server with roles/policies.
- HTTPS is required in production and CORS uses explicit trusted origins.
- Secrets are managed outside source control.
- Sensitive values are not logged.
- 401 and 403 behavior is tested.
- Automated tests run in CI.

## Completion criteria
The module is complete when the security design is documented, protected endpoints enforce the intended rules, token renewal/revocation is tested, and the security checklist has been reviewed.
