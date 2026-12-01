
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

# # Module-02-Entity-Framework-Core
# Lesson 02 — Introduction to Entity Framework Core

## Goal
Understand EF Core, ORMs, entities, `DbContext`, LINQ, and the difference between Database First and Code First.

## 1. What is an ORM?
ORM stands for *Object-Relational Mapper*. It maps C# objects to relational tables and lets applications query and persist data using .NET code.

**Entity Framework Core (EF Core)** is Microsoft's ORM for .NET applications.

## 2. Core concepts
- **Entity:** a C# class representing a persisted table/object.
- **Property:** represents a field/column.
- **DbContext:** the unit of work that manages database access.
- **DbSet<TEntity>:** represents a set of entities of a given type.
- **LINQ:** enables strongly typed queries in C#.
- **Change Tracking:** tracks entity changes for persistence.

Conceptual example:
```csharp
public class Customer
{
    public int CustomerId { get; set; }
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}
```

This class is illustrative only. In this project, the authoritative model will be generated from the actual SQL Server schema.

## 3. Database First vs. Code First
| Approach | Workflow |
|---|---|
| Database First | The existing database is the source; EF Core generates classes and mappings. |
| Code First | Classes/configuration are the source; migrations update the database. |

This roadmap uses **Database First** because `SQLRoadmapTrainingDB` already exists.

## 4. Conceptual LINQ query
```csharp
var activeCustomers = await context.Customers
    .Where(customer => customer.IsActive)
    .OrderBy(customer => customer.FullName)
    .ToListAsync();
```

This example assumes the table and properties exist with these names. Verify them in the scaffolded model before using it.

## 5. Inspect generated SQL
EF Core translates supported LINQ expressions into SQL. To inspect a query's SQL:

```csharp
var query = context.Customers
    .Where(customer => customer.IsActive);

Console.WriteLine(query.ToQueryString());
```

`ToQueryString()` is useful during development and troubleshooting. Avoid exposing sensitive information in logs.

## Exercise
1. Explain what an ORM is.
2. Describe the difference between `DbContext` and `DbSet`.
3. Explain why Database First fits our existing database.
4. Identify the filter and ordering parts of the sample query.

## Completion criteria
You understand how EF Core maps tables to entities and why we will generate the model from the actual database.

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

