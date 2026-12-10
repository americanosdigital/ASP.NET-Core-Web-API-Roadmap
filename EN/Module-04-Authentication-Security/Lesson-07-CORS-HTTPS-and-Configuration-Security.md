
--------------------------------------------------------------------------------------------------------------------------------------------------
<div>

<hr />

<h2>☕ Apoie o meu trabalho</h2>

<p>Se você acha este projeto útil e gostaria de apoiar meu aprendizado contínuo e minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>

<h2>☕ Support my work</h2>

<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
  <a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
    <img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
    <img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Buy me a coffee">
  </a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

<hr />

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------

# Module 04 — Authentication and Security
# Lesson 07 — CORS, HTTPS, and Configuration Security

## Learning objectives
Understand CORS, configure origin policies in ASP.NET Core, explain HTTPS/TLS and HSTS, and manage secrets safely across environments.

## What is CORS?
Cross-Origin Resource Sharing is a browser security mechanism that controls which origins may read responses from a web application hosted at another origin. An origin is the combination of scheme, host, and port. For example, `https://app.example.com` and `https://api.example.com` are different origins.

**CORS is not authentication or authorization.** It mainly controls browser access to responses; it does not prevent Postman, server-side applications, or scripts from calling an API directly.

```mermaid
flowchart TD
  A[Angular frontend] --> B[ASP.NET Core API]
  B --> C{CORS policy}
  C -->|Allowed origin| D[Browser can read response]
  C -->|Not allowed| E[Browser blocks access to response]
```

## Configure CORS

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendPolicy", policy =>
        policy.WithOrigins("https://app.example.com")
              .AllowAnyHeader()
              .AllowAnyMethod());
});

var app = builder.Build();
app.UseHttpsRedirection();
app.UseCors("FrontendPolicy");
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

Replace the sample origin with the real frontend origin. Use explicit origins, methods, and headers where practical. If cookies or credentials are required, configure them deliberately; never combine `AllowAnyOrigin()` with `AllowCredentials()`. CORS middleware order matters, especially with routing, authentication, and authorization.

## Preflight requests
For some cross-origin requests, the browser first sends an `OPTIONS` preflight request describing the intended method and headers. The API must return the appropriate CORS headers for the browser to proceed. Do not manually treat CORS as an API authentication mechanism.

## HTTPS and TLS
HTTPS protects data in transit through TLS encryption and server authentication. Use HTTPS for login, tokens, and all production API traffic. In ASP.NET Core, `UseHttpsRedirection()` can redirect HTTP requests, while development certificates can be managed with:

```bash
dotnet dev-certs https --check
dotnet dev-certs https --trust
```

Production certificates and TLS termination depend on the hosting platform or reverse proxy. Configure trusted forwarded headers only for known proxies; do not blindly trust arbitrary forwarded values.

## HSTS
HTTP Strict Transport Security tells browsers to use HTTPS for future requests. Enable it in production after confirming HTTPS is correctly configured. Be cautious with `includeSubDomains` and preload because they affect all covered subdomains.

```csharp
if (!app.Environment.IsDevelopment())
{
    app.UseHsts();
}
```

## Secrets and configuration
Never hard-code passwords, API keys, signing keys, or production connection strings in source control. Use:
- .NET Secret Manager for local development (it is not an encrypted production vault).
- Environment variables or a managed secret store in deployment.
- Separate configuration per environment, without committing real secrets.

Example commands:

```bash
dotnet user-secrets init
dotnet user-secrets set "Jwt:SecretKey" "development-only-placeholder"
```

Environment variable names use double underscores for nested configuration, for example `Jwt__SecretKey`. Use platform-specific secret management for CI/CD and production.

## Additional protections
- Apply rate limiting to login and sensitive endpoints.
- Validate input on the server and use parameterized database access/EF Core.
- Return safe error responses; do not expose stack traces in production.
- Never log passwords, access tokens, refresh tokens, or connection strings.
- Protect cookie-based authentication against CSRF.

## Practical exercise
1. Configure a named CORS policy for the frontend origin.
2. Verify HTTPS redirection in a development environment.
3. Move a development secret to User Secrets.
4. Configure environment-specific values without committing credentials.
5. Add rate limiting to the login endpoint and verify validation/error behavior.

## Validation checklist
- Only expected frontend origins are allowed.
- Credentialed CORS uses explicit origins.
- Production traffic uses HTTPS and HSTS is enabled only when appropriate.
- Secrets are absent from source control and logs.
- Error responses do not expose internal details.
- Authentication, authorization, and CORS are treated as separate controls.

## Official references
- [ASP.NET Core CORS](https://learn.microsoft.com/aspnet/core/security/cors)
- [Enforce HTTPS in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/enforcing-ssl)
- [Safe storage of app secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets)
- [ASP.NET Core rate limiting](https://learn.microsoft.com/aspnet/core/performance/rate-limit)

--------------------------------------------------------------------------------------------------------------------------------------------------
<div>

<hr />

<h2>☕ Apoie o meu trabalho</h2>

<p>Se você acha este projeto útil e gostaria de apoiar meu aprendizado contínuo e minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>

<h2>☕ Support my work</h2>

<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
  <a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
    <img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
    <img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Buy me a coffee">
  </a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

<hr />

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------

