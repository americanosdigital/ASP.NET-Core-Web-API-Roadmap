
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
# Lesson 08 — Unit Testing with xUnit and Moq

## Objectives
Test rules and use cases in isolation, without requiring a web server or a real database.

## Tools
- **xUnit:** testing framework.
- **Moq:** creates test doubles/mocks for dependencies.
- **FluentAssertions (optional):** more expressive assertions, if adopted by the project.

Install Moq in the test project, using a compatible version:
```bash
dotnet add tests/SalesManagement.UnitTests package Moq
```

## Illustrative example
```csharp
[Fact]
public async Task ExecuteAsync_ShouldReturnConflict_WhenEmailAlreadyExists()
{
    var repository = new Mock<ICustomerRepository>();
    repository
        .Setup(x => x.EmailExistsAsync("ana@example.com", It.IsAny<CancellationToken>()))
        .ReturnsAsync(true);

    var useCase = new CreateCustomerUseCase(repository.Object);

    var result = await useCase.ExecuteAsync(
        new CreateCustomerCommand("Ana", "ana@example.com"),
        CancellationToken.None);

    Assert.False(result.IsSuccess);
    Assert.Equal("Customer.EmailAlreadyExists", result.ErrorCode);
}
```
Adapt constructors, interfaces, and error codes to your implementation.

## What to test
- Successful execution.
- Invalid data.
- Duplicate email or an equivalent conflict.
- Missing entity.
- Expected dependency failures, where relevant.

## Unit vs. integration tests
- **Unit test:** tests an isolated unit; mocks replace dependencies.
- **Integration test:** verifies real components working together, such as EF Core and SQL Server.

EF Core's InMemory provider does not fully reproduce SQL Server relational behavior. For integration tests, prefer an isolated suitable database or disposable environment. Never run destructive tests against your study database or production.

## Commands
```bash
dotnet test
dotnet test --verbosity normal
```

## Exercise
Write at least three tests for customer creation: success, duplicate email, and invalid input.

## Final checklist
- [ ] Tests are independent and repeatable.
- [ ] Unit tests do not depend on the real database.
- [ ] Test names describe the scenario and expected result.
- [ ] `dotnet build` and `dotnet test` pass.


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
