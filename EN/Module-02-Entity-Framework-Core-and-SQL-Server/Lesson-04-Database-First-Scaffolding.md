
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
# Lesson 04 — Database First: scaffolding the existing database

## Goal
Generate entity classes and the `DbContext` from the actual tables in `SQLRoadmapTrainingDB`.

## 1. Required preconditions
Before running the command:
- Complete Lesson 01.
- Confirm exact schema and table names.
- Confirm primary and foreign keys.
- Back up the database if it contains important data.
- Confirm the connection string works and the account can read the schema.

## 2. Run scaffolding
From `src/SalesManagement.Api`, use a command like this. **Replace table names with those confirmed in Lesson 01.** Remove any `--table` argument for a table that does not exist.

```bash
dotnet ef dbcontext scaffold "Name=ConnectionStrings:DefaultConnection" Microsoft.EntityFrameworkCore.SqlServer --context SalesDbContext --context-dir Data --output-dir Models/Database --table Customers --table Products --no-onconfiguring
```

If `Orders` and `OrderItems` exist and have been confirmed, add:
```text
--table Orders --table OrderItems
```

If the tables are in another schema, specify it explicitly using the supported syntax, such as `--schema dbo`, and inspect the generated result.

## 3. Command breakdown
- `dbcontext scaffold`: reads the database schema and generates the model.
- `Name=ConnectionStrings:DefaultConnection`: reads the configured connection string.
- `Microsoft.EntityFrameworkCore.SqlServer`: SQL Server provider.
- `--context SalesDbContext`: generated context name.
- `--context-dir Data`: context output directory.
- `--output-dir Models/Database`: entity output directory.
- `--table`: limits the included tables.
- `--no-onconfiguring`: prevents writing the connection string into generated code.

## 4. Review generated files
Check:
- All expected entities were generated.
- C# types match SQL data types.
- Nullable properties reflect database nullability.
- Keys and relationships are mapped.
- The context contains `DbSet` properties for selected tables.
- No connection string was written into source code.

## 5. Re-scaffolding
Scaffolding can overwrite generated files. Commit your work before running it again and avoid editing generated entity files directly. Prefer partial classes, additional configuration, and DTOs for customizations.

## Exercise
Run scaffolding only after validating the actual table names. Record the final command and the list of generated files.

## Completion criteria
The project contains `SalesDbContext` and entities mapped to the existing schema, with no migrations or database changes.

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

