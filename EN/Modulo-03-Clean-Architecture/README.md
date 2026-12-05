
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


# Module 03 — Clean Architecture

## Goal
Organize the SalesManagement API into clear layers with controlled dependencies and unit tests. By the end, you should be able to explain the dependency rule, keep business rules independent from infrastructure, and test use cases without requiring SQL Server.

## Prerequisites
- Module 01 — Web API Fundamentals.
- Module 02 — Entity Framework Core and SQL Server.
- A compiling solution and a verified connection to `SQLRoadmapTrainingDB`.

> **Important:** this module reuses the existing `SQLRoadmapTrainingDB`. Do not create another database or change existing tables without inspecting the schema. Customer examples are illustrative; adapt names, properties, and namespaces to your actual project.

## Reference structure
```text
SalesManagement/
├── src/
│   ├── SalesManagement.Api/
│   ├── SalesManagement.Application/
│   ├── SalesManagement.Domain/
│   └── SalesManagement.Infrastructure/
└── tests/
    └── SalesManagement.UnitTests/
```

## Dependency rule
- **Domain:** entities, value objects, and core business rules. It does not depend on EF Core, SQL Server, ASP.NET Core, or Infrastructure.
- **Application:** use cases, contracts, and orchestration. It depends on Domain.
- **Infrastructure:** persistence and external integrations. It implements contracts defined by inner layers.
- **Api:** HTTP entry point and composition root. It configures DI and translates results into HTTP responses.

Dependencies point inward: `Infrastructure -> Application/Domain`, `Application -> Domain`. Domain remains independent.

## Lessons
1. Introduction to Clean Architecture
2. Layers and Separation of Concerns
3. Structuring the Solution
4. Dependency Injection and Dependency Inversion
5. Repository Pattern and Unit of Work
6. Services and Use Cases
7. Validation, Errors, and Result Pattern
8. Unit Testing with xUnit and Moq

## Study workflow
Follow the lessons in order. Make small commits, build, and run tests after each change. Do not blindly move EF Core scaffolded classes: inspect dependencies, namespaces, and configuration first.

## Completion checklist
- [ ] Projects and references created without unwanted dependencies.
- [ ] Business rules moved out of controllers.
- [ ] Application interfaces implemented by Infrastructure.
- [ ] DI configured at a clear composition root.
- [ ] Errors mapped to appropriate HTTP responses.
- [ ] Unit tests pass.
- [ ] `dotnet build` and `dotnet test` succeed.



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

