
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
# Lesson 07 — Validation, Errors, and Result Pattern

## Validation categories
- **Input:** format, required fields, and request limits.
- **Application:** rules required to execute a use case.
- **Domain:** invariants that must always hold.
- **Infrastructure:** technical failures, such as database unavailability.

Do not confuse input validation with business rules. Important rules should not exist only in a controller.

## Result Pattern
An explicit result can represent success or an expected failure:
```csharp
public sealed record Result<T>(
    bool IsSuccess,
    T? Value,
    string? ErrorCode,
    string? ErrorMessage)
{
    public static Result<T> Success(T value)
        => new(true, value, null, null);

    public static Result<T> Failure(string code, string message)
        => new(false, default, code, message);
}
```
This is a teaching example. In production, consider richer error types and avoid exposing sensitive internal messages.

## HTTP mapping in Api
- Successful creation: `201 Created`.
- Invalid input: `400 Bad Request`.
- Missing resource: `404 Not Found`.
- Business conflict, such as duplicate email: `409 Conflict`.
- Unexpected failure: `500 Internal Server Error`.

Application should not know `IActionResult`, `StatusCodes`, or `ProblemDetails`. Api performs the translation. Consider `ProblemDetails` and `IExceptionHandler` to standardize unexpected errors.

## Security
Do not return stack traces, connection strings, or internal database details to clients. Log technical details carefully.

## Exercise
Define error codes for a use case and map each code to the appropriate HTTP status in the controller.

## Check
Use Swagger/OpenAPI to test success, invalid input, not found, and conflict scenarios.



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
