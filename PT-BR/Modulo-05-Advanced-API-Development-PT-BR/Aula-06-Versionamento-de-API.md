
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
# Aula 06 — Versionamento de API

## Objetivo
Evoluir contratos sem quebrar consumidores existentes inesperadamente.

## Estratégias
- URL: `/api/v1/products`.
- Query string: `?api-version=1.0`.
- Header.
- Media type.

Escolha uma estratégia consistente, documentada e compatível com clientes e gateway.

## Planejamento
1. Identifique a mudança.
2. Avalie compatibilidade.
3. Preserve a versão anterior quando necessário.
4. Documente depreciação e prazos.
5. Teste todas as versões suportadas.

Até mudanças aditivas podem afetar clientes estritos.

## Exemplo de rota explícita

```csharp
[ApiController]
[Route("api/v1/products")]
public class ProductsV1Controller : ControllerBase
{
    [HttpGet]
    public IActionResult Get() => Ok();
}
```

Para versionamento formal, use biblioteca API Versioning compatível com ASP.NET Core/.NET 10 e siga sua documentação atual para leitores de versão, convenções e OpenAPI. APIs e pacotes podem mudar entre releases.

## OpenAPI e exercício
Documente cada versão claramente. Planeje uma mudança incompatível em `/api/v2` e escreva testes provando que v1 continua funcionando.

## Checklist
- [ ] Estratégia documentada.
- [ ] Mudanças incompatíveis não são silenciosas.
- [ ] OpenAPI identifica versões.
- [ ] Política de depreciação definida.
- [ ] Testes cobrem versões suportadas.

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

