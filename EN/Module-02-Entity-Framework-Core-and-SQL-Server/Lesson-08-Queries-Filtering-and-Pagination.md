
--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
## ☕ Apoie o meu trabalho

Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; 
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

Obrigado pelo seu apoio! ❤️

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------

# Module-02-Entity-Framework-Core
# Lesson 08 — Queries, filtering, and pagination

## Goal
Build efficient LINQ queries with optional filters, sorting, and pagination.

## 1. Filtering
Example for products, if the entity and properties exist:
```csharp
var query = dbContext.Products.AsNoTracking();

if (onlyActive)
{
    query = query.Where(product => product.IsActive);
}

if (!string.IsNullOrWhiteSpace(search))
{
    query = query.Where(product =>
        product.ProductName.Contains(search));
}
```

## 2. Sorting
```csharp
query = query
    .OrderBy(product => product.ProductName)
    .ThenBy(product => product.ProductId);
```
Use stable ordering so records do not move unpredictably between pages.

## 3. Pagination
```csharp
var pageNumber = Math.Max(request.PageNumber, 1);
var pageSize = Math.Clamp(request.PageSize, 1, 100);

var totalItems = await query.CountAsync();

var items = await query
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync();
```

## 4. Paged response DTO
```csharp
public sealed class PagedResult<T>
{
    public IReadOnlyList<T> Items { get; init; } = [];
    public int PageNumber { get; init; }
    public int PageSize { get; init; }
    public int TotalItems { get; init; }
    public int TotalPages =>
        (int)Math.Ceiling(TotalItems / (double)PageSize);
}
```

Build the response:
```csharp
var response = new PagedResult<ProductResponseDto>
{
    Items = items.Select(product => new ProductResponseDto
    {
        // Map allowed properties from the actual model.
    }).ToList(),
    PageNumber = pageNumber,
    PageSize = pageSize,
    TotalItems = totalItems
};
```

## 5. Performance practices
- Project only required columns with `Select`.
- Use `AsNoTracking` for read-only queries.
- Apply filters before `ToListAsync`.
- Set a maximum page size.
- Avoid loading entire tables unnecessarily.
- Inspect existing indexes before proposing new ones.
- Use `ToQueryString()` to inspect SQL during development.

## Final module exercise
Implement a paginated query for one verified table (for example, `Products` if it exists), including filtering and sorting. Test different pages and page sizes.

## Completion checklist
- [ ] Existing database validated.
- [ ] EF Core packages installed.
- [ ] Connection string kept out of Git.
- [ ] Scaffold run with verified tables.
- [ ] `DbContext` registered.
- [ ] Async queries working.
- [ ] CRUD tested against existing tables.
- [ ] Verified relationships queried.
- [ ] Filtering and pagination implemented.

**Next module:** Module 03 — Architecture and Best Practices / Clean Architecture.

--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
## ☕ Apoie o meu trabalho

Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; 
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

Obrigado pelo seu apoio! ❤️

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------

