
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
# Lesson 05 — Caching

## Goal
Reduce repeated work and latency without compromising consistency or user isolation.

## Types
- `IMemoryCache`: local to one instance.
- `IDistributedCache`: shared across instances (for example, Redis).
- Output caching: HTTP response caching.
- Client/proxy HTTP caching: controlled by headers.

## In-memory cache

```csharp
builder.Services.AddMemoryCache();
```

Illustrative service:

```csharp
public sealed class CatalogService(
    IMemoryCache cache,
    IProductRepository repository)
{
    public async Task<IReadOnlyList<ProductDto>> GetProductsAsync(
        CancellationToken cancellationToken)
    {
        return await cache.GetOrCreateAsync(
            "catalog:products",
            async entry =>
            {
                entry.AbsoluteExpirationRelativeToNow =
                    TimeSpan.FromMinutes(2);
                return await repository.GetAllAsync(cancellationToken);
            }) ?? [];
    }
}
```

Adapt types and methods to the actual project. Invalidate after create/update/delete operations.

## Output and distributed caching
ASP.NET Core output caching uses `AddOutputCache`, `UseOutputCache`, and endpoint policies. Verify APIs for the framework version in use. `IDistributedCache` requires serialization, namespaced keys, expiration, failure behavior, and invalidation.

Never share personalized/authenticated responses across users. Consider tenant, permissions, language, and headers. Do not cache tokens or sensitive data without a security review.

## HTTP caching and exercise
Use `Cache-Control` deliberately: private responses may need `private` or `no-store`; stable public data may allow shared caching. Cache a public catalog query briefly, measure repository calls, and invalidate after updates.

## Checklist
- [ ] Suitable data selected.
- [ ] TTL defined.
- [ ] Invalidation planned.
- [ ] Keys isolate users/tenants.
- [ ] Cache failure behavior controlled.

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
