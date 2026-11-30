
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
# Lesson 06 — HTTP Status Codes and Error Handling

## 1. Objective
Learn how HTTP status codes communicate the result of a request and how to return errors consistently.

## 2. HTTP status categories
| Range | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client request error |
| 5xx | Server error |

## 3. Common API status codes
| Code | Meaning | Example |
|---|---|---|
| 200 OK | Request succeeded | Successful query |
| 201 Created | Resource created | Customer registered |
| 202 Accepted | Request accepted for processing | Asynchronous operation |
| 204 No Content | Success with no response body | Update or delete |
| 400 Bad Request | Invalid request | Malformed data |
| 401 Unauthorized | Not authenticated | Missing or invalid token |
| 403 Forbidden | Not allowed | User lacks permission |
| 404 Not Found | Resource not found | Unknown ID |
| 409 Conflict | Conflict with current state | Duplicate email |
| 422 Unprocessable Content | Semantically invalid content | Validation rule, depending on API contract |
| 500 Internal Server Error | Unexpected server failure | Unhandled exception |

## 4. Returning status codes from Controllers
Examples:

```csharp
return Ok(data);                    // 200
return CreatedAtAction(...);        // 201
return NoContent();                 // 204
return BadRequest("Invalid data");  // 400
return Unauthorized();              // 401
return Forbid();                     // 403
return NotFound();                   // 404
return Conflict("Duplicate email"); // 409
```

Choose the code that best represents the result and keep the API contract consistent.

## 5. Errors and sensitive information
- Do not expose stack traces, passwords, tokens, or internal details in production responses.
- Record technical details in logs, taking care not to log sensitive data.
- Return clear and useful messages to API consumers.
- Distinguish expected errors from unexpected failures.

## 6. Problem Details
ASP.NET Core supports standardized responses using the Problem Details format. An initial configuration in `Program.cs` can look like this:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddProblemDetails();

var app = builder.Build();

app.UseExceptionHandler();
app.UseStatusCodePages();

app.MapGet("/api/example-error", () =>
    Results.Problem(
        title: "Example error",
        detail: "This endpoint demonstrates a Problem Details response.",
        statusCode: StatusCodes.Status400BadRequest));

app.Run();
```

Middleware availability and exact behavior depend on the pipeline configuration. In real applications, configure it for each environment and test response formats.

## 7. Exercises
1. Request a missing ID and return 404.
2. Send an invalid request and return 400.
3. Create a resource and confirm 201.
4. Update or delete a resource and confirm 204 when there is no response body.
5. Observe how the API represents an error using Problem Details.

## 8. Checklist
- [ ] I know the HTTP status code categories.
- [ ] I know when to use 200, 201, 204, 400, 401, 403, 404, 409, and 500.
- [ ] I avoid exposing internal details.
- [ ] I understand the Problem Details format.

## 9. Next lesson
In Lesson 07, we will document and test the API using OpenAPI and Swagger UI.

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

