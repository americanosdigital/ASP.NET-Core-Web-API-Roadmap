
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
# Lesson 03 — SQL Server connection configuration

## Goal
Add EF Core packages and configure a connection string without storing credentials in the repository.

## 1. Verify the SDK
In a terminal:
```bash
dotnet --info
dotnet --list-sdks
```
Confirm that the .NET 10 SDK is installed and that the solution builds with the available SDK.

## 2. Navigate to the project
Adjust the path to match your solution:
```bash
cd src/SalesManagement.Api
```

## 3. Install packages
```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
```

Install the CLI tool:
```bash
dotnet tool install --global dotnet-ef
```
If it is already installed:
```bash
dotnet tool update --global dotnet-ef
```
Verify:
```bash
dotnet ef --version
```

Keep Microsoft.EntityFrameworkCore packages on the same major version, compatible with the target framework. For this project, use the EF Core 10.x line with .NET 10.

## 4. Store the connection string in User Secrets
From the project directory:
```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=SQLRoadmapTrainingDB;Trusted_Connection=True;TrustServerCertificate=True;"
```

Adjust `Server=localhost` for your SQL Server installation. For a named instance, the format may be `Server=localhost\\SQLEXPRESS`. For SQL authentication, store username and password only in User Secrets or a secrets vault; never commit them to Git.

> `TrustServerCertificate=True` can be useful for local development, but should not be adopted automatically in production. Configure TLS/certificates correctly in production.

## 5. Register the context in Program.cs
The context type `SalesDbContext` will be generated in the next lessons:

```csharp
using Microsoft.EntityFrameworkCore;
using SalesManagement.Api.Data;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

var connectionString =
    builder.Configuration.GetConnectionString("DefaultConnection")
    ?? throw new InvalidOperationException(
        "Connection string 'DefaultConnection' was not found.");

builder.Services.AddDbContext<SalesDbContext>(options =>
    options.UseSqlServer(connectionString));

var app = builder.Build();

app.MapControllers();

app.Run();
```

Do not replace your entire existing `Program.cs` without comparing it first. Preserve existing registrations such as OpenAPI/Swagger and other required services.

## Exercise
- Configure User Secrets.
- Confirm that `dotnet user-secrets list` shows the key (do not publish output if it contains a secret).
- Do not attempt a database connection using a context that has not been generated yet.

## Completion criteria
Packages are installed, `dotnet-ef` is available, and the connection string is stored outside Git.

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

