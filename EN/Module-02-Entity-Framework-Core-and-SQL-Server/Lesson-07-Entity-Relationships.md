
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
# Lesson 07 — Entity relationships

## Goal
Understand how EF Core represents relationships that already exist in the SQL Server schema.

## 1. Common relationship types
- One-to-many (1:N): one customer can have multiple orders.
- Many-to-many (N:N): multiple records on each side are related, usually through a join table.
- One-to-one (1:1): an entity is associated with at most one entity on the other side.

These are conceptual examples. Implement only relationships confirmed by the database foreign keys.

## 2. Navigation properties
Scaffolding may generate:
- a foreign-key property, such as `CustomerId`;
- a reference navigation, such as `Customer`;
- a collection navigation, such as `Orders`.

Exact names depend on the schema and scaffold output.

## 3. Loading related data
### Eager loading
```csharp
var orders = await dbContext.Orders
    .Include(order => order.Customer)
    .AsNoTracking()
    .ToListAsync();
```

### Projection with Select
```csharp
var result = await dbContext.Orders
    .AsNoTracking()
    .Select(order => new
    {
        order.OrderId,
        CustomerName = order.Customer.FullName
    })
    .ToListAsync();
```

Use these examples only if `Orders`, `OrderId`, `Customer`, and `FullName` exist with these names in the generated model.

## 4. Avoid serialization problems
Returning entities with navigation properties can create cycles or expose too much data. Prefer projecting to DTOs:
```csharp
var result = await dbContext.Orders
    .AsNoTracking()
    .Select(order => new OrderSummaryDto
    {
        // Map properties that exist in your actual model.
    })
    .ToListAsync();
```

## 5. N+1 and query behavior
Avoid issuing a separate query for every item in a collection. Use appropriate `Include` or projections and inspect generated SQL. Do not enable lazy loading without understanding its impact.

## Exercise
1. Identify actual foreign keys from Lesson 01.
2. Locate corresponding navigation properties in generated entities.
3. Write a query that returns related data.
4. Project the result to a DTO without exposing the full entity.

## Completion criteria
You can explain and query the database's actual relationships without inventing links that do not exist.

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

