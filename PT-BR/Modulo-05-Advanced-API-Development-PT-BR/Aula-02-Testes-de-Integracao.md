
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
# Aula 02 — Testes de Integração

## Objetivo
Verificar a integração entre roteamento, middleware, serialização, validação, autenticação e acesso a dados.

## WebApplicationFactory
Use `WebApplicationFactory<TEntryPoint>` do pacote `Microsoft.AspNetCore.Mvc.Testing`, compatível com a versão do framework.

```csharp
using System.Net;
using Microsoft.AspNetCore.Mvc.Testing;
using Xunit;

public class ProductsEndpointTests
    : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public ProductsEndpointTests(WebApplicationFactory<Program> factory)
        => _client = factory.CreateClient();

    [Fact]
    public async Task GetProducts_ReturnsExpectedStatus()
    {
        var response = await _client.GetAsync("/api/products");
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
    }
}
```

A rota é ilustrativa. `Program` precisa estar acessível ao projeto de testes; alguns templates exigem `public partial class Program { }` no projeto da API.

## Banco de dados
- SQL Server de teste isolado: maior fidelidade ao provider.
- Banco efêmero/containerizado: útil em CI quando disponível.
- SQLite em memória: relacional, mas não replica todas as diferenças do SQL Server.
- EF Core InMemory: não reproduz constraints, SQL ou comportamento relacional.

**Não execute testes destrutivos em `SQLRoadmapTrainingDB` de desenvolvimento.** Use banco de teste separado, configuração isolada e dados previsíveis.

## O que validar
Verifique status HTTP, headers relevantes e contrato JSON, não apenas se a resposta foi 200.

```csharp
var response = await _client.GetAsync("/api/products");
response.EnsureSuccessStatusCode();
var json = await response.Content.ReadAsStringAsync();
Assert.False(string.IsNullOrWhiteSpace(json));
```

Para endpoints protegidos, teste 401 sem autenticação, 403 sem permissão e sucesso para usuário autorizado. Use credenciais de teste, nunca segredos de produção.

## Exercício
Teste um GET existente e um cenário de recurso inexistente. Inclua os cenários de autenticação quando aplicável.

## Checklist
- [ ] A fábrica inicializa a API.
- [ ] Configuração e dados são isolados.
- [ ] Banco de desenvolvimento não é modificado.
- [ ] Status e contrato são verificados.
- [ ] Testes podem ser repetidos.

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

