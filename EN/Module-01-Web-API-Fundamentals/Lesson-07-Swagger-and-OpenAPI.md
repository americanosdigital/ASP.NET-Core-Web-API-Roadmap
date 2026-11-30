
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
# Lesson 07 — Swagger and OpenAPI

## 1. Objective
Understand OpenAPI documentation and use Swagger UI to view and test endpoints.

## 2. OpenAPI and Swagger
- **OpenAPI** is a standard specification for describing HTTP APIs.
- **Swagger** is the name of a set of tools that work with the OpenAPI specification.
- **Swagger UI** displays documentation in an interactive interface, when configured.

Documentation helps developers and API consumers understand routes, parameters, models, responses, and authentication requirements.

## 3. Inspect the project
ASP.NET Core templates may configure OpenAPI document generation differently depending on the SDK version and selected options. Check `Program.cs` and the `.csproj` file before adding packages.

## 4. Configure Swashbuckle
If the project does not already include Swagger UI, add the package:

```bash
dotnet add package Swashbuckle.AspNetCore
```

Configure services and middleware in `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.MapControllers();

app.Run();
```

If the project already has OpenAPI configuration, avoid registering duplicate services or middleware. Adapt the existing setup and check the documentation for the installed package version.

## 5. Run and test
```bash
dotnet restore
dotnet build
dotnet run
```

Find the local application URL in the terminal. With the default Swashbuckle setup, the UI is commonly available at `/swagger`.

Example:
```text
https://localhost:<port>/swagger
```

The actual port is displayed by the terminal or launch profile.

## 6. What to inspect in the UI
- Endpoint list.
- HTTP methods.
- Route and query parameters.
- Expected JSON request body.
- Response codes.
- Try-it-out request execution.

## 7. Exercise
1. Open Swagger UI.
2. Find `GET /api/customers`.
3. Select Try it out and execute.
4. Test `GET /api/customers/{id}` with an existing and a missing ID.
5. Observe the status code and response body.

## 8. Best practices
- Use clear names and descriptions.
- Document success and error responses.
- Do not publish internal endpoint documentation without considering access.
- Do not include secrets in examples.
- In production, explicitly decide whether documentation should be public or protected.

## 9. Checklist
- [ ] I understand OpenAPI and Swagger.
- [ ] I configured Swagger UI or identified the existing OpenAPI setup.
- [ ] I viewed the endpoints.
- [ ] I executed a request through the UI.

## 10. Next lesson
In Lesson 08, we will organize API contracts using DTOs and separate input and output models.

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

