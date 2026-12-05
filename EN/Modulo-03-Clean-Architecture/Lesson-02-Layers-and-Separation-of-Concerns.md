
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
# Lesson 02 — Layers and Separation of Concerns

## Responsibilities

| Layer | Belongs here | Avoid |
|---|---|---|
| Domain | Entities, value objects, invariants | EF Core, HTTP, SQL |
| Application | Use cases, DTOs, interfaces, application validation | Controllers, concrete DbContext |
| Infrastructure | DbContext, migrations, concrete repositories, integrations | Core business rules |
| Api | Endpoints/controllers, middleware, DI, configuration | Complex SQL and business rules |

## DTOs and entities
An entity represents a domain concept. A DTO transfers data across a boundary, such as from the API to a use case. Do not automatically expose EF Core entities as public API contracts; that couples HTTP contracts to persistence models.

## Thin controllers
A controller should receive a request, call a use case, and translate its result into HTTP. It should not own business rules, complex transactions, or large queries.

## Dependencies to avoid
- Domain referencing Infrastructure.
- Domain using `DbContext` or `IActionResult`.
- Application depending on `ControllerBase`.
- Infrastructure deciding business invariants that belong in the domain.

## Exercise
Choose an existing endpoint. List its responsibilities and classify each one in the correct layer. Document the plan before moving code.

## Check
Review project references and `using` statements. Domain and Application should compile without depending on ASP.NET Core or EF Core, unless an explicit, justified architectural decision says otherwise.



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
