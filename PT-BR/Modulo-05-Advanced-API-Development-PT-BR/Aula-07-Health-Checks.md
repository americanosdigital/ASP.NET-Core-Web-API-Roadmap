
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
# Aula 07 — Health Checks

## Objetivo
Permitir que orquestradores e monitoramento saibam se a aplicação está viva e pronta para receber tráfego.

## Liveness e readiness
- **Liveness:** processo está ativo e não travou irrecuperavelmente?
- **Readiness:** aplicação está pronta para atender, considerando dependências essenciais?

Não inclua dependências opcionais no liveness se isso puder causar reinicializações em cascata.

## Configuração básica

```csharp
builder.Services.AddHealthChecks();

var app = builder.Build();
app.MapHealthChecks("/health");
app.MapHealthChecks("/health/ready");
```

Em produção, configure checks e filtros distintos para liveness/readiness, conforme a infraestrutura.

## SQL Server e segurança
Registre health check de SQL Server com pacote compatível, se o banco for essencial. Configure a connection string via Secret Manager, variável de ambiente ou cofre de segredos. Nunca a versione. Proteja endpoints de diagnóstico e não exponha nomes de servidores, exceções ou detalhes internos.

## Exercício
Crie endpoints separados para liveness e readiness. Inclua SQL Server na readiness se indispensável e valide o comportamento quando o banco estiver indisponível.

## Checklist
- [ ] Objetivos de liveness/readiness separados.
- [ ] Dependências essenciais identificadas.
- [ ] Diagnóstico não expõe segredos.
- [ ] Monitoramento interpreta os status.
- [ ] Falhas temporárias não causam reinicializações desnecessárias.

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

