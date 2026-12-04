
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
&nbsp; 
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
# Aula 01 — Introdução à Clean Architecture

## Objetivos
- Entender por que separar responsabilidades.
- Conhecer Domain, Application, Infrastructure e Api.
- Compreender a regra de dependência.

## Conceito
Clean Architecture organiza o software para que regras de negócio importantes não fiquem presas a detalhes externos, como banco de dados, framework web ou serviços de terceiros. O objetivo não é criar o maior número possível de projetos, mas tornar o sistema mais fácil de entender, testar e evoluir.

## Camadas
- **Domain:** conceitos e regras centrais do negócio.
- **Application:** operações que o sistema oferece e coordenação dos casos de uso.
- **Infrastructure:** EF Core, SQL Server, arquivos, mensageria e integrações.
- **Api:** controllers/endpoints, autenticação HTTP, configuração e composição.

## Exemplo de fluxo — POST /api/customers
1. A Api recebe a requisição e valida seu formato básico.
2. A Application executa o caso de uso de criação.
3. O Domain aplica invariantes de negócio.
4. Um contrato da Application é atendido por uma implementação da Infrastructure.
5. A Api converte o resultado em `201 Created`, `400 Bad Request` ou outro status adequado.

## Regra principal
Camadas externas podem conhecer as internas, mas as internas não devem depender das externas. Domain não deve importar `DbContext`, `ControllerBase` ou tipos HTTP.

## O que Clean Architecture não é
- Não é sinônimo de microservices.
- Não exige dezenas de projetos ou interfaces para cada classe.
- Não elimina a necessidade de conhecer SQL ou EF Core.
- Não significa que todo método precisa de uma abstração.

## Exercício
Desenhe o fluxo atual de criação de Customer no seu projeto. Identifique controller, regra de negócio e acesso a dados. Marque o que deveria ficar em cada camada.

## Validação
Explique com suas palavras por que uma regra de negócio não deve depender diretamente do SQL Server.
 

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
&nbsp; 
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
