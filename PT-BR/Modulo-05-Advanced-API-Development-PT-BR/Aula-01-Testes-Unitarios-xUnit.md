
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

# Módulo 05 — Desenvolvimento Avançado de APIs
# Aula 01 — Testes Unitários com xUnit

## Objetivo
Testar pequenas unidades de comportamento isoladamente. Testes unitários devem ser rápidos, determinísticos e independentes de SQL Server, rede ou serviços externos.

## Projeto de testes
Se ainda não existir um projeto equivalente, crie-o na raiz da solução:

```bash
dotnet new xunit -n SalesManagement.UnitTests
dotnet sln add SalesManagement.UnitTests/SalesManagement.UnitTests.csproj
dotnet add SalesManagement.UnitTests reference src/SalesManagement.Domain/SalesManagement.Domain.csproj
```

Ajuste caminhos e nomes à solução real. Não crie um projeto duplicado.

## Exemplo: Arrange–Act–Assert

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
        var order = new Order();       // Arrange
        order.AddItem(12.50m, 2);      // Act
        Assert.Equal(25m, order.Total); // Assert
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

## Boas práticas
- Use `[Fact]` para um cenário e `[Theory]` para múltiplos dados.
- Teste comportamento observável, não métodos privados.
- Evite estado mutável compartilhado entre testes.
- Não use mocks para regras de domínio puras.
- Para serviços de aplicação, simule dependências por interfaces quando necessário.

## Executar

```bash
dotnet test
dotnet test --filter FullyQualifiedName~OrderTests
```

## Exercício
Teste uma regra real do projeto: cálculo, validação ou transição de status. Consulte o modelo real antes de adaptar o exemplo.

## Checklist
- [ ] Cenários válidos e inválidos cobertos.
- [ ] Testes não acessam SQL Server.
- [ ] Nomes descrevem cenário e resultado.
- [ ] `dotnet test` passa.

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
