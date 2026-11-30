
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

# Module 01 — Web API Fundamentals
# Lesson 03 — Creating the First Web API

## 1. Objective
Create, run, and understand the initial structure of an ASP.NET Core Web API application.

## 2. Create the solution and project
In a terminal, navigate to your workspace and run:

```bash
mkdir SalesManagement
cd SalesManagement
dotnet new sln -n SalesManagement
dotnet new webapi -n SalesManagement.Api -f net10.0
dotnet sln add SalesManagement.Api/SalesManagement.Api.csproj
```

> The `-f net10.0` option assumes the .NET 10 SDK is installed. If it is not installed, check `dotnet --list-sdks` and adjust the target framework to an available version. Do not mix framework versions.

## 3. Restore, build, and run
```bash
cd SalesManagement.Api
dotnet restore
dotnet build
dotnet run
```

The terminal displays the HTTP/HTTPS addresses where the application is listening. Open the displayed address and add the sample endpoint path provided by the template, if available.

Press `Ctrl+C` to stop the application.

## 4. Understand the main files
- `Program.cs`: application entry point and service/HTTP pipeline configuration.
- `SalesManagement.Api.csproj`: project settings and target framework.
- `appsettings.json`: non-secret application settings.
- `Properties/launchSettings.json`: local launch profiles.
- `Controllers/` or endpoint files: where HTTP endpoints are defined, depending on the template.

The exact structure can vary by SDK version and template options.

## 5. Minimal endpoint example
A Minimal API application can contain the following in `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/api/health", () =>
    Results.Ok(new { status = "Healthy" }));

app.Run();
```

If the template already contains code, adapt the existing file rather than duplicating declarations. Run the application again:

```bash
dotnet run
```

Call `GET /api/health`. The expected response is JSON with `status` set to `Healthy`.

## 6. Key concepts
- **Build:** compiles the project.
- **Run:** starts the application.
- **Endpoint:** an HTTP address that handles a request.
- **Pipeline:** a sequence of components that process requests and responses.

## 7. Checklist
- [ ] Solution created.
- [ ] Web API project created.
- [ ] `dotnet restore` completed.
- [ ] `dotnet build` completed without errors.
- [ ] Application started with `dotnet run`.
- [ ] Health endpoint tested.

## 8. Next lesson
In Lesson 04, we will study Controllers and Endpoints and organize the API to handle HTTP requests.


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

