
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
# Aula 03 — Logging Estruturado com Serilog

## Objetivo
Registrar eventos úteis para diagnóstico sem expor informações confidenciais.

## Logging estruturado
Prefira propriedades nomeadas:

```csharp
_logger.LogInformation(
    "Pedido {OrderId} processado em {ElapsedMilliseconds} ms",
    orderId,
    elapsedMilliseconds);
```

## Integração
Adicione versões compatíveis dos pacotes `Serilog.AspNetCore` e do sink escolhido (por exemplo, Console). Exemplo:

```csharp
using Serilog;

var builder = WebApplication.CreateBuilder(args);

builder.Host.UseSerilog((context, services, configuration) =>
    configuration
        .ReadFrom.Configuration(context.Configuration)
        .ReadFrom.Services(services)
        .Enrich.FromLogContext()
        .WriteTo.Console());

builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
```

Se já houver logging configurado, integre a configuração existente em vez de duplicar providers. Os níveis podem variar por ambiente.

## Níveis
- Trace: diagnóstico muito detalhado.
- Debug: desenvolvimento.
- Information: eventos normais relevantes.
- Warning: situação inesperada não necessariamente fatal.
- Error: operação falhou.
- Critical: falha grave.

## Correlação e segurança
Use identificadores de trace/correlação para relacionar eventos da mesma requisição. Nunca registre senhas, códigos, JWTs, refresh tokens, cookies, connection strings, chaves, cabeçalho Authorization ou dados pessoais sensíveis. Evite registrar a mesma exceção em várias camadas sem contexto adicional.

## Exercício
Registre ID do recurso, resultado e duração de uma operação. Confirme que nenhum segredo aparece no console.

## Checklist
- [ ] Logs estruturados e níveis adequados.
- [ ] Contexto/correlação disponível.
- [ ] Segredos e dados sensíveis omitidos.
- [ ] Stack traces não são enviados ao cliente em produção.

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

