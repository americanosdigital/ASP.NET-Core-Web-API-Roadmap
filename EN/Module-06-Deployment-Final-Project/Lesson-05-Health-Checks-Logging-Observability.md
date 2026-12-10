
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

# Module 06 — Deployment and Final Project
# Lesson 05 — Health Checks, Logging, and Observability

## 1. Goal

In production, you need to know whether the application is running, can handle requests, and has healthy dependencies. Observability combines logs, metrics, and traces.

## 2. Health checks

Register health checks and endpoints in `Program.cs`:

```csharp
builder.Services.AddHealthChecks();

var app = builder.Build();

app.MapHealthChecks("/health");
app.MapHealthChecks("/health/ready");
```

This creates basic endpoints. In a real system, distinguish:

- **Liveness:** indicates whether the process is alive; it should not fail only because an external dependency is temporarily unavailable.
- **Readiness:** indicates whether an instance is ready to receive traffic; it may check critical dependencies.

For readiness, register specific checks for the database, queue, or other services. Do not publicly expose internal details, connection strings, or stack traces. Restrict diagnostic endpoints as appropriate.

## 3. Structured logging

Use structured message templates:

```csharp
logger.LogInformation(
    "Order {OrderId} created for customer {CustomerId}",
    order.Id,
    order.CustomerId);
```

Avoid string interpolation when you want structured properties. Never log passwords, tokens, payment-card data, or unnecessary personal data.

## 4. Log levels

| Level | Use |
|---|---|
| Trace | Very detailed diagnostics |
| Debug | Development troubleshooting |
| Information | Relevant normal events |
| Warning | Unexpected but recoverable condition |
| Error | Failure preventing an operation |
| Critical | Severe failure requiring immediate attention |

Adjust levels per environment. Avoid logging every request with excessive detail without considering volume and cost.

## 5. Metrics and traces

- **Metrics:** latency, request rate, errors, CPU/memory usage.
- **Traces:** follow an operation across services.
- **Logs:** record events with context.

OpenTelemetry provides standardized instrumentation and export. Define retention, access controls, and telemetry data protection.

## 6. Exercise

1. Implement liveness and readiness endpoints.
2. Add a database health check using the appropriate package/provider.
3. Write structured logs for an operation.
4. Simulate a dependency failure and observe the result.
5. Document which production alerts would be useful.

## References

- [Health checks in ASP.NET Core](https://learn.microsoft.com/aspnet/core/host-and-deploy/health-checks)
- [Logging in .NET](https://learn.microsoft.com/dotnet/core/extensions/logging)
- [OpenTelemetry .NET](https://opentelemetry.io/docs/languages/dotnet/)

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
