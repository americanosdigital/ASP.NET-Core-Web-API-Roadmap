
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
# Lesson 06 — CRUD with Entity Framework Core

## Goal
Implement basic read, create, update, and delete operations using EF Core asynchronously.

> The examples below assume that the `Customer` entity and listed properties were confirmed in scaffolding. Adjust names and fields to match the actual model. Do not copy assumed properties.

## 1. Query all records
```csharp
var customers = await dbContext.Customers
    .AsNoTracking()
    .OrderBy(customer => customer.FullName)
    .ToListAsync();
```
`AsNoTracking()` is useful for read-only queries when change tracking is not needed.

## 2. Query by ID
```csharp
var customer = await dbContext.Customers
    .AsNoTracking()
    .FirstOrDefaultAsync(customer => customer.CustomerId == id);
```

## 3. Create a record
Accept a validated DTO, map it to an entity, and save:
```csharp
var customer = new Customer
{
    FullName = request.FullName,
    Email = request.Email,
    Phone = request.Phone
};

dbContext.Customers.Add(customer);
await dbContext.SaveChangesAsync();
```
Use only properties that actually exist and respect database-generated columns such as identity values and defaults.

## 4. Update a record
Load the entity, check that it exists, and update only allowed fields:
```csharp
var customer = await dbContext.Customers
    .FirstOrDefaultAsync(customer => customer.CustomerId == id);

if (customer is null)
{
    // Return 404 Not Found from the controller.
}

customer.FullName = request.FullName;
customer.Phone = request.Phone;

await dbContext.SaveChangesAsync();
```
Avoid updating entities directly from client input or overwriting fields that should not be editable.

## 5. Delete a record
```csharp
var customer = await dbContext.Customers
    .FirstOrDefaultAsync(customer => customer.CustomerId == id);

if (customer is null)
{
    // Return 404 Not Found.
}
else
{
    dbContext.Customers.Remove(customer);
    await dbContext.SaveChangesAsync();
}
```
A delete may fail if related records exist or referential-integrity rules prevent it. Verify behavior before testing.

## 6. Good practices
- Prefer async methods (`ToListAsync`, `FirstOrDefaultAsync`, `SaveChangesAsync`).
- Use DTOs and validation.
- Return HTTP 404 when a record is not found.
- Do not expose exceptions or SQL to API consumers.
- Handle unique-constraint and referential-integrity errors.
- Avoid unnecessary `SaveChanges` calls inside loops.

## Exercise
Implement endpoints to list, retrieve by ID, and create customers. Then implement update and delete using the actual scaffolded model.

## Completion criteria
CRUD operations run locally against SQL Server and return appropriate HTTP responses.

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

