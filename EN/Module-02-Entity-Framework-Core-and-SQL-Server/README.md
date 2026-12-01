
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

# Module 02 — Entity Framework Core and SQL Server

## Goal
Connect `SalesManagement.Api` to the existing `SQLRoadmapTrainingDB` database, learn Entity Framework Core, and implement data access using the **Database First** approach.

> **Important:** this module reuses the database created in the SQL Developer Roadmap. Do not create another database, run migrations, or change existing tables during these lessons. Inspect the actual schema first.

## Lessons
1. [Database preparation and validation](Lesson-01-Database-Preparation-and-Validation.md)
2. [Introduction to Entity Framework Core](Lesson-02-Introduction-to-Entity-Framework-Core.md)
3. [SQL Server connection configuration](Lesson-03-SQL-Server-Connection.md)
4. [Database First — scaffolding the existing database](Lesson-04-Database-First-Scaffolding.md)
5. [DbContext and generated entities](Lesson-05-DbContext-and-Entities.md)
6. [CRUD with Entity Framework Core](Lesson-06-CRUD-with-EF-Core.md)
7. [Entity relationships](Lesson-07-Entity-Relationships.md)
8. [Queries, filtering, and pagination](Lesson-08-Queries-Filtering-and-Pagination.md)

## Prerequisites
- SQL Server and SQL Server Management Studio (SSMS).
- The ASP.NET Core Web API repository and `SalesManagement` solution.
- .NET 10 SDK installed (verify with `dotnet --list-sdks`).
- Access to `SQLRoadmapTrainingDB`.
- Basic C#, LINQ, and HTTP knowledge.

## Suggested structure
```text
aspnet-core-webapi-roadmap/
├── PT-BR/Modulo-02-Entity-Framework-Core/
├── EN/Module-02-Entity-Framework-Core/
└── src/SalesManagement.Api/
    ├── Data/
    ├── Models/Database/
    ├── Controllers/
    ├── DTOs/
    └── Program.cs
```

## Module safety rules
- Never commit passwords or secrets to GitHub.
- Use User Secrets during local development.
- Do not manually edit generated entity files without understanding the scaffolding process.
- Do not run `database update`, `migrations add`, or schema-changing commands in this module.
- Adjust the scaffold table list to the exact names found in SSMS.

## Completion criteria
The API should connect to the existing database, run asynchronous queries, perform CRUD operations on verified tables, and support filtering/pagination. Only implement entities and relationships that actually exist in the database.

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


