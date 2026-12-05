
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
# Aula 06 — Services e Casos de Uso

## Caso de uso
Um caso de uso representa uma ação que o sistema oferece, como criar um Customer. Ele coordena validação, regras do domínio e persistência sem conhecer detalhes HTTP.

## Fluxo sugerido
1. A Api recebe `CreateCustomerRequest`.
2. Mapeia a entrada para um comando/DTO da Application.
3. `CreateCustomerService` verifica regras necessárias.
4. O Domain protege invariantes.
5. O repositório persiste a entidade.
6. A Application retorna um resultado.
7. A Api converte o resultado em resposta HTTP.

## Exemplo de contrato
```csharp
public sealed record CreateCustomerCommand(string FullName, string Email);

public interface ICreateCustomerUseCase
{
    Task<Result<int>> ExecuteAsync(
        CreateCustomerCommand command,
        CancellationToken cancellationToken);
}
```
`Result<T>` será apresentado na Aula 07. Nomes e campos são exemplos; alinhe-os ao modelo real.

## Controller enxuto
O controller deve delegar a operação ao caso de uso. Evite colocar regras de negócio e chamadas diretas ao `DbContext` nele.

## Cancelamento
Propague `CancellationToken` desde o endpoint até consultas e gravações assíncronas. Isso permite interromper operações quando a requisição é cancelada.

## Evite
- Serviços gigantes com responsabilidades sem relação.
- Um service por método sem necessidade.
- Retornar `IActionResult` da Application.
- Colocar regras de negócio somente no controller.

## Exercício
Implemente o caso de uso de criação com uma interface na Application e implementação adequada. Mantenha a Api responsável pela comunicação HTTP.

## Validação
Teste o caso de uso sem iniciar o servidor web e sem abrir conexão com SQL Server.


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

