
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

# Module 05 — Advanced API Development
# Lesson 01 — Unit Testing with xUnit

## Goal
Test small units of behavior in isolation. Unit tests should be fast, deterministic, and independent of SQL Server, network calls, or external services.

## Test project
If no equivalent project exists, create one from the solution root:

```bash
dotnet new xunit -n SalesManagement.UnitTests
dotnet sln add SalesManagement.UnitTests/SalesManagement.UnitTests.csproj
dotnet add SalesManagement.UnitTests reference src/SalesManagement.Domain/SalesManagement.Domain.csproj
```

Adjust names and paths to the actual solution. Do not create a duplicate project.

## Arrange–Act–Assert example

```csharp
public sealed class Order
{
    public decimal Total { get; private set; }

    public void AddItem(decimal unitPrice, int quantity)
    {
        if (unitPrice <= 0)
            throw new ArgumentOutOfRangeException(nameof(unitPrice));
        if (quantity <= 0)
            throw new ArgumentOutOfRangeException(nameof(quantity));

        Total += unitPrice * quantity;
    }
}
```

```csharp
using Xunit;

public class OrderTests
{
    [Fact]
    public void AddItem_WithValidValues_UpdatesTotal()
    {
        var order = new Order();
        order.AddItem(12.50m, 2);
        Assert.Equal(25m, order.Total);
    }

    [Theory]
    [InlineData(0, 1)]
    [InlineData(-1, 1)]
    [InlineData(10, 0)]
    public void AddItem_WithInvalidValues_Throws(decimal price, int quantity)
    {
        var order = new Order();
        Assert.Throws<ArgumentOutOfRangeException>(
            () => order.AddItem(price, quantity));
    }
}
```

## Best practices
Use `[Fact]` for one scenario and `[Theory]` for multiple data sets. Test observable behavior rather than private methods. Avoid shared mutable state. Do not mock pure domain rules; use fakes/mocks for interface dependencies when useful.

## Run

```bash
dotnet test
dotnet test --filter FullyQualifiedName~OrderTests
```

## Exercise
Test a real project rule: calculation, validation, or status transition. Inspect the actual model before adapting the example.

## Checklist
- [ ] Valid and invalid scenarios covered.
- [ ] Tests do not access SQL Server.
- [ ] Names describe scenario and outcome.
- [ ] `dotnet test` passes.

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
