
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

# Módulo 06 — Deployment e Projeto Final
# Aula 05 — Health Checks, Logs e Observabilidade

## 1. Objetivo

Em produção, é necessário saber se a aplicação está funcionando, se consegue atender requisições e se suas dependências estão saudáveis. Observabilidade combina logs, métricas e traces.

## 2. Health checks

Adicione serviços e endpoints no `Program.cs`:

```csharp
builder.Services.AddHealthChecks();

var app = builder.Build();

app.MapHealthChecks("/health");
app.MapHealthChecks("/health/ready");
```

O exemplo acima cria endpoints básicos. Em um cenário real, diferencie:

- **Liveness:** indica se o processo está vivo; não deve falhar apenas porque uma dependência externa está temporariamente indisponível.
- **Readiness:** indica se a instância está pronta para receber tráfego; pode verificar dependências essenciais.

Para readiness, registre checks específicos para banco, fila ou outros serviços. Não exponha detalhes internos, connection strings ou stack traces publicamente. Restrinja endpoints de diagnóstico conforme o ambiente.

## 3. Logging estruturado

Use templates estruturados:

```csharp
logger.LogInformation(
    "Pedido {OrderId} criado para o cliente {CustomerId}",
    order.Id,
    order.CustomerId);
```

Evite interpolação de strings quando quiser preservar propriedades estruturadas. Nunca registre senhas, tokens, dados de cartão ou dados pessoais desnecessários.

## 4. Níveis de log

| Nível | Uso |
|---|---|
| Trace | Detalhamento muito alto |
| Debug | Diagnóstico durante desenvolvimento |
| Information | Eventos normais relevantes |
| Warning | Situação inesperada recuperável |
| Error | Falha que impede uma operação |
| Critical | Falha grave que exige atenção imediata |

Ajuste níveis por ambiente. Evite registrar cada requisição com excesso de detalhes sem avaliar volume e custo.

## 5. Métricas e traces

- **Métricas:** latência, taxa de requisições, erros, uso de CPU/memória.
- **Traces:** acompanham uma operação através de serviços.
- **Logs:** registram eventos com contexto.

OpenTelemetry oferece instrumentação e exportação padronizada. Defina retenção, controle de acesso e proteção dos dados de telemetria.

## 6. Exercício

1. Implemente endpoints de liveness e readiness.
2. Adicione um health check para o banco de dados usando o pacote/provedor adequado.
3. Registre logs estruturados em uma operação.
4. Simule falha de dependência e observe o resultado.
5. Documente quais alertas seriam importantes em produção.

## Referências

- [Health checks in ASP.NET Core](https://learn.microsoft.com/aspnet/core/host-and-deploy/health-checks)
- [Logging in .NET](https://learn.microsoft.com/dotnet/core/extensions/logging)
- [OpenTelemetry .NET](https://opentelemetry.io/docs/languages/dotnet/)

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
