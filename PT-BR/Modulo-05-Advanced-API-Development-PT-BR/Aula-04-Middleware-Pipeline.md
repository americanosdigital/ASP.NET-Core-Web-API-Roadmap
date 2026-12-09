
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
# Aula 04 — Middleware e Pipeline HTTP

## Objetivo
Entender a passagem da requisição pelo pipeline e implementar componentes transversais.

## Ordem importa
Middleware executa na ordem de registro na ida e em ordem inversa na resposta. Autenticação deve ocorrer antes da autorização. Exemplo simplificado:

```csharp
var app = builder.Build();

app.UseExceptionHandler();
app.UseHttpsRedirection();
app.UseCors("Frontend");
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.Run();
```

A ordem exata depende dos recursos usados. Compare com o pipeline atual; não copie cegamente.

## Erros padronizados
Considere `AddProblemDetails` e `UseExceptionHandler` na versão de ASP.NET Core utilizada:

```csharp
builder.Services.AddProblemDetails();

var app = builder.Build();
app.UseExceptionHandler();
```

Em produção, retorne mensagem genérica e identificador de rastreamento. Registre detalhes técnicos apenas no servidor.

## Middleware personalizado

```csharp
public sealed class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    public RequestTimingMiddleware(
        RequestDelegate next,
        ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        await _next(context);
        timer.Stop();

        _logger.LogInformation(
            "HTTP {Method} {Path} status {StatusCode}, {ElapsedMs} ms",
            context.Request.Method,
            context.Request.Path,
            context.Response.StatusCode,
            timer.ElapsedMilliseconds);
    }
}
```

Registro: `app.UseMiddleware<RequestTimingMiddleware>();`

Não leia nem armazene indiscriminadamente corpos de requisição/resposta: isso afeta streaming, memória e privacidade. Evite registrar query strings sensíveis.

## Exercício e checklist
Adicione o middleware e confirme método, rota, status e duração nos logs. Revise a ordem do pipeline, formato dos erros e exposição de dados.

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

