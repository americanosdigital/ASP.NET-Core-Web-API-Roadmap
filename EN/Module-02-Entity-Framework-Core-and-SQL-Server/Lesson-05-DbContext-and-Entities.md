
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
# Lesson 05 — DbContext and generated entities

## Goal
Understand the generated context, its lifetime, and entity metadata without changing the database schema.

## 1. The role of DbContext
`SalesDbContext` represents a unit of work with the database. It:
- exposes entity sets through `DbSet`;
- manages queries and changes;
- tracks entity state;
- coordinates `SaveChanges` and `SaveChangesAsync`.

## 2. Registering the context in Program.cs
After scaffolding, confirm the namespace and context name match the generated files:

```csharp
builder.Services.AddDbContext<SalesDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));
```

`AddDbContext` registers the context as Scoped by default, which fits the lifetime of an HTTP request.

## 3. Entity vs. DTO
- Entity: persisted model mapped to the database.
- DTO: API input/output contract.
- ViewModel: presentation model, when applicable.

Do not return database entities directly from public endpoints. DTOs control exposed fields and help avoid navigation-property serialization cycles.

## 4. Check connectivity
After registering the context, a simple check can verify connectivity:

```csharp
var canConnect = await dbContext.Database.CanConnectAsync();
```

Use this in a protected diagnostic endpoint or a local test. Do not expose internal database details to API clients.

## 5. Inspect model metadata
You can inspect entity types mapped by the context:

```csharp
var entityTypes = dbContext.Model.GetEntityTypes();

foreach (var entityType in entityTypes)
{
    Console.WriteLine(entityType.Name);
}
```

## Exercise
1. Locate `SalesDbContext`.
2. Identify the generated `DbSet` properties.
3. Review how keys and relationships are configured.
4. Run a connectivity check locally.

## Completion criteria
You can locate the context, explain its role, and distinguish persisted entities from API DTOs.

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

