
--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
<p>## ☕ Apoie o meu trabalho</p>
<p>## ☕ Support my work</p>

<p>Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>
<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; &nbsp; &nbsp; &nbsp;
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------


# Módulo 03 — Clean Architecture
# Aula 08 — Testes Unitários com xUnit e Moq

## Objetivos
Testar regras e casos de uso isoladamente, sem depender de servidor web ou banco real.

## Ferramentas
- **xUnit:** framework de testes.
- **Moq:** criação de mocks para dependências.
- **FluentAssertions (opcional):** assertions mais expressivas, se adotado no projeto.

Instale Moq no projeto de testes, usando uma versão compatível:
```bash
dotnet add tests/SalesManagement.UnitTests package Moq
```

## Exemplo ilustrativo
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
Adapte construtores, interfaces e códigos de erro à implementação real.

## O que testar
- Cenário de sucesso.
- Dados inválidos.
- E-mail duplicado ou conflito equivalente.
- Entidade inexistente.
- Falhas esperadas de dependências, quando fizer sentido.

## Teste unitário x integração
- **Unitário:** testa uma unidade isolada; mocks substituem dependências.
- **Integração:** verifica componentes reais trabalhando juntos, por exemplo EF Core e SQL Server.

O provider InMemory do EF Core não reproduz completamente o comportamento relacional do SQL Server. Para testes de integração, prefira um banco isolado apropriado ou ambiente descartável. Nunca execute testes destrutivos no banco de estudo ou em produção.

## Comandos
```bash
dotnet test
dotnet test --verbosity normal
```

## Exercício
Escreva pelo menos três testes para o caso de uso de criação: sucesso, e-mail duplicado e entrada inválida.

## Checklist final
- [ ] Testes independentes e repetíveis.
- [ ] Sem dependência do banco real nos testes unitários.
- [ ] Nomes dos testes descrevem cenário e resultado.
- [ ] `dotnet build` e `dotnet test` passam.
 


--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
<p>## ☕ Apoie o meu trabalho</p>
<p>## ☕ Support my work</p>

<p>Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>
<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; &nbsp; &nbsp; &nbsp;
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------
