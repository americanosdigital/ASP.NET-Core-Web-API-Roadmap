
--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
<p>## ☕ Apoie o meu trabalho</p>
<p>## ☕ Support my work</p>

<p>Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>
<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; &nbsp; &nbsp; &nbsp;
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------


# Module 03 — Clean Architecture
# Lesson 03 — Structuring the Solution

## Goal
Create the architecture projects without damaging the existing API.

## Before you start
Commit your work or create a backup. Confirm the `.sln` file and the actual Api project name. The commands below assume the solution root and a project named `SalesManagement.Api`.

## Create projects
```bash
dotnet new classlib -n SalesManagement.Domain -o src/SalesManagement.Domain
dotnet new classlib -n SalesManagement.Application -o src/SalesManagement.Application
dotnet new classlib -n SalesManagement.Infrastructure -o src/SalesManagement.Infrastructure
dotnet new xunit -n SalesManagement.UnitTests -o tests/SalesManagement.UnitTests
```

## Add projects to the solution
```bash
dotnet sln add src/SalesManagement.Domain/SalesManagement.Domain.csproj
dotnet sln add src/SalesManagement.Application/SalesManagement.Application.csproj
dotnet sln add src/SalesManagement.Infrastructure/SalesManagement.Infrastructure.csproj
dotnet sln add tests/SalesManagement.UnitTests/SalesManagement.UnitTests.csproj
```

## Add project references
```bash
dotnet add src/SalesManagement.Application reference src/SalesManagement.Domain
dotnet add src/SalesManagement.Infrastructure reference src/SalesManagement.Application
dotnet add src/SalesManagement.Infrastructure reference src/SalesManagement.Domain
dotnet add src/SalesManagement.Api reference src/SalesManagement.Application
dotnet add src/SalesManagement.Api reference src/SalesManagement.Infrastructure
dotnet add tests/SalesManagement.UnitTests reference src/SalesManagement.Domain
dotnet add tests/SalesManagement.UnitTests reference src/SalesManagement.Application
```
Adjust the Api path if your project is elsewhere. Infrastructure may need EF Core packages compatible with the version already used by your solution.

## Verify
```bash
dotnet sln list
dotnet build
dotnet test
```

## Existing project warning
Do not move `SalesDbContext`, scaffolded entities, or migrations without reviewing namespaces, `DbSet` properties, configurations, connection strings, and references. Infrastructure is a common destination for persistence code, but migrate incrementally. Keep using `SQLRoadmapTrainingDB`.

## Exercise
Create the projects, add references, and commit the result. Do not refactor every file yet.

## Check
`dotnet build` and `dotnet test` should pass. Record any package or reference adjustments.


--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
<p>## ☕ Apoie o meu trabalho</p>
<p>## ☕ Support my work</p>

<p>Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>
<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; &nbsp; &nbsp; &nbsp;
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------
