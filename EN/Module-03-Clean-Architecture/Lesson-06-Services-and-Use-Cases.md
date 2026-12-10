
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
# Lesson 06 — Services and Use Cases

## Use case
A use case represents an action the system offers, such as creating a customer. It coordinates validation, domain rules, and persistence without knowing HTTP details.

## Suggested flow
1. Api receives `CreateCustomerRequest`.
2. It maps the input to an Application command/DTO.
3. `CreateCustomerService` checks required rules.
4. Domain protects invariants.
5. The repository persists the entity.
6. Application returns a result.
7. Api translates the result into an HTTP response.

## Example contract
```csharp
public sealed record CreateCustomerCommand(string FullName, string Email);

public interface ICreateCustomerUseCase
{
    Task<Result<int>> ExecuteAsync(
        CreateCustomerCommand command,
        CancellationToken cancellationToken);
}
```
`Result<T>` is introduced in Lesson 07. Names and fields are examples; align them with your actual model.

## Thin controller
The controller should delegate the operation to the use case. Avoid placing business rules and direct `DbContext` calls in it.

## Cancellation
Pass `CancellationToken` from the endpoint through asynchronous queries and writes. This allows operations to stop when a request is cancelled.

## Avoid
- Huge services with unrelated responsibilities.
- One service per method without a clear reason.
- Returning `IActionResult` from Application.
- Keeping business rules only in controllers.

## Exercise
Implement the create use case with an interface in Application and an appropriate implementation. Keep Api responsible for HTTP communication only.

## Check
Test the use case without starting the web server or opening a SQL Server connection.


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
