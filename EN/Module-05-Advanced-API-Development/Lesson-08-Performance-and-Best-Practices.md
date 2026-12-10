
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

# Module 05 — Advanced API Development
# Lesson 08 — Performance and Best Practices

## Goal
Find bottlenecks and improve latency, throughput, and resource usage through reproducible measurements.

## Measure first
Record p50/p95/p99 latency, requests per second, error rate, CPU, memory, and SQL query duration. Use representative load and environments.

## EF Core and SQL Server
Project only required columns with `Select`; use `AsNoTracking()` for suitable read-only queries; avoid N+1; use deterministic ordering for pagination; inspect execution plans before adding indexes; avoid loading huge collections.

```csharp
var pageSize = Math.Clamp(request.PageSize, 1, 100);
var page = Math.Max(request.Page, 1);

var items = await dbContext.Products
    .AsNoTracking()
    .OrderBy(product => product.Id)
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .Select(product => new ProductDto(product.Id, product.Name))
    .ToListAsync(cancellationToken);
```

This is illustrative. Verify actual property names/types. For very large data sets, consider cursor/keyset pagination.

## I/O, HTTP, and concurrency
Use asynchronous I/O and propagate `CancellationToken`; do not use `Task.Run` to disguise synchronous I/O. Return lean DTOs, configure timeouts/limits, and consider compression based on CPU cost. Never share one `DbContext` across concurrent operations.

## Exercise
Measure a slow or large-response endpoint, identify the cause, make one focused change, and compare p95 latency, SQL, and memory. Record evidence in GitHub.

## Final checklist
- [ ] Unit and integration tests run.
- [ ] Structured, safe logging configured.
- [ ] Middleware and errors consistent.
- [ ] Cache expiration and invalidation defined.
- [ ] Versioning documented.
- [ ] Liveness/readiness configured.
- [ ] Optimizations based on measurements.
- [ ] `SQLRoadmapTrainingDB` preserved; no schema changes without review.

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
