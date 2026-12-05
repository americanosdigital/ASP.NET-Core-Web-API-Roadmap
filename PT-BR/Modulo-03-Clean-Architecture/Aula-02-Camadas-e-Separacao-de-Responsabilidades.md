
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
# Aula 02 — Camadas e Separação de Responsabilidades

## Responsabilidades

| Camada | Deve conter | Evite colocar |
|---|---|---|
| Domain | Entidades, value objects, invariantes | EF Core, HTTP, SQL |
| Application | Use cases, DTOs, interfaces, validação de aplicação | Controller, DbContext concreto |
| Infrastructure | DbContext, migrations, repositories concretos, integrações | Regras centrais de negócio |
| Api | Endpoints/controllers, middleware, DI, configuração | Consultas SQL complexas e regras de negócio |

## DTOs e entidades
Uma entidade representa um conceito do domínio. Um DTO transporta dados entre fronteiras, por exemplo, da API para um caso de uso. Não exponha automaticamente entidades do EF Core como contrato público da API: isso acopla o contrato HTTP ao modelo de persistência.

## Controllers enxutos
Um controller deve receber a requisição, chamar um caso de uso e traduzir o resultado para HTTP. Ele não deve concentrar regras de negócio, transações complexas ou consultas extensas.

## Dependências a evitar
- Domain referenciando Infrastructure.
- Domain usando `DbContext` ou `IActionResult`.
- Application dependendo de `ControllerBase`.
- Infrastructure decidindo regras de negócio que deveriam ser invariantes do domínio.

## Exercício
Escolha um endpoint existente. Liste cada responsabilidade encontrada e classifique-a na camada correta. Não mova código ainda; primeiro documente o plano.

## Validação
Confira os `using` e referências de projeto. Domain e Application devem compilar sem depender de ASP.NET Core ou EF Core, salvo decisão arquitetural explícita e justificada.
 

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
