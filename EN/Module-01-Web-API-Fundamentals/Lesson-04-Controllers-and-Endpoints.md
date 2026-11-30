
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
# Lesson 04 — Controllers and Endpoints

## 1. Objective
Understand endpoints and controllers and learn two common ways to build ASP.NET Core APIs: Minimal APIs and Controller-based APIs.

## 2. What is an endpoint?
An endpoint is a combination of an HTTP method and a route that identifies an operation exposed by an API. For example, `GET /api/customers` represents an operation to retrieve customers.

## 3. Minimal APIs
Minimal APIs let you declare endpoints directly in the application pipeline, usually in `Program.cs`.

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/api/health", () =>
    Results.Ok(new { status = "Healthy" }));

app.Run();
```

They are useful for small APIs, simple services, and straightforward endpoints.

## 4. Controllers
Controllers group actions related to a resource. They are useful as an API grows and requires organization, filters, conventions, and explicit separation.

Enable controllers in `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();
```

Create `Controllers/HealthController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace SalesManagement.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class HealthController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok(new { status = "Healthy" });
    }
}
```

The resulting route is `GET /api/health`.

## 5. Important attributes
- `[ApiController]`: enables useful API behaviors, including automatic model validation responses in supported scenarios.
- `[Route]`: defines the base route.
- `[HttpGet]`, `[HttpPost]`, `[HttpPut]`, `[HttpDelete]`: associate actions with HTTP methods.
- `ControllerBase`: the recommended base class for API controllers.

## 6. IActionResult and ActionResult<T>
`IActionResult` allows different HTTP results. `ActionResult<T>` also communicates the expected response type and is useful for typed APIs.

```csharp
[HttpGet("{id:int}")]
public ActionResult<object> GetById(int id)
{
    if (id <= 0)
        return BadRequest();

    return Ok(new { id, name = "Example" });
}
```

## 7. Exercise
1. Add `HealthController`.
2. Run the application.
3. Test `GET /api/health`.
4. Observe the HTTP status and JSON body.
5. Compare it with the Minimal API implementation.

## 8. Checklist
- [ ] I understand the endpoint concept.
- [ ] I know the difference between Minimal APIs and Controllers.
- [ ] I configured `AddControllers` and `MapControllers`.
- [ ] I tested `GET /api/health`.

## 9. Next lesson
In Lesson 05, we will apply HTTP methods to CRUD operations.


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

