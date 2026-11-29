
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

# Módulo 01 — Fundamentos da Web API
# Aula 04 — Controllers e Endpoints

## 1. Objetivo
Entender o que são endpoints e controllers e conhecer duas formas comuns de criar APIs no ASP.NET Core: Minimal APIs e Controller-based APIs.

## 2. O que é um endpoint?
Um endpoint é uma combinação de método HTTP e rota que identifica uma operação disponível na API. Por exemplo, `GET /api/customers` representa uma operação de consulta de clientes.

## 3. Minimal APIs
Minimal APIs permitem declarar endpoints diretamente no pipeline da aplicação, geralmente em `Program.cs`.

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/api/health", () =>
    Results.Ok(new { status = "Healthy" }));

app.Run();
```

São úteis para APIs pequenas, serviços simples e endpoints diretos.

## 4. Controllers
Controllers agrupam ações relacionadas a um recurso. São úteis quando a API cresce e exige organização, filtros, convenções e separação mais explícita.

Habilite controllers em `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();
```

Crie `Controllers/HealthController.cs`:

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

A rota resultante é `GET /api/health`.

## 5. Atributos importantes
- `[ApiController]`: habilita comportamentos úteis para APIs, incluindo validação automática de modelos em cenários suportados.
- `[Route]`: define a rota base.
- `[HttpGet]`, `[HttpPost]`, `[HttpPut]`, `[HttpDelete]`: associam ações aos métodos HTTP.
- `ControllerBase`: classe-base recomendada para controllers de API.

## 6. IActionResult e ActionResult<T>
`IActionResult` permite retornar diferentes resultados HTTP. `ActionResult<T>` também comunica o tipo de resposta esperado e é útil em APIs tipadas.

Exemplo:

```csharp
[HttpGet("{id:int}")]
public ActionResult<object> GetById(int id)
{
    if (id <= 0)
        return BadRequest();

    return Ok(new { id, name = "Example" });
}
```

## 7. Exercício
1. Adicione `HealthController`.
2. Execute a aplicação.
3. Teste `GET /api/health`.
4. Observe o status HTTP e o corpo JSON.
5. Compare a implementação com Minimal API.

## 8. Checklist
- [ ] Entendi o conceito de endpoint.
- [ ] Conheço a diferença entre Minimal APIs e Controllers.
- [ ] Configurei `AddControllers` e `MapControllers`.
- [ ] Testei `GET /api/health`.

## 9. Próxima aula
Na Aula 05, vamos aplicar os métodos HTTP em operações CRUD.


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
