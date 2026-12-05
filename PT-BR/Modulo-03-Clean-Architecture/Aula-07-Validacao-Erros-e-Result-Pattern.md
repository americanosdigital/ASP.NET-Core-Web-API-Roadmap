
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
# Aula 07 — Validação, Erros e Result Pattern

## Tipos de validação
- **Entrada:** formato, campos obrigatórios e limites do request.
- **Aplicação:** regras necessárias para executar o caso de uso.
- **Domínio:** invariantes que sempre devem ser verdadeiras.
- **Infraestrutura:** falhas técnicas, como indisponibilidade do banco.

Não confunda validação de entrada com regra de negócio. Uma regra importante não deve existir apenas no controller.

## Result Pattern
Um resultado explícito pode representar sucesso ou falha esperada:
```csharp
public sealed record Result<T>(
    bool IsSuccess,
    T? Value,
    string? ErrorCode,
    string? ErrorMessage)
{
    public static Result<T> Success(T value)
        => new(true, value, null, null);

    public static Result<T> Failure(string code, string message)
        => new(false, default, code, message);
}
```
É um exemplo didático; em produção, considere tipos de erro mais ricos e evite mensagens internas sensíveis.

## Mapeamento HTTP na Api
- Criação bem-sucedida: `201 Created`.
- Entrada inválida: `400 Bad Request`.
- Recurso inexistente: `404 Not Found`.
- Conflito de negócio, como e-mail duplicado: `409 Conflict`.
- Falha inesperada: `500 Internal Server Error`.

A Application não deve conhecer `IActionResult`, `StatusCodes` ou `ProblemDetails`. A Api faz a tradução. Considere `ProblemDetails` e `IExceptionHandler` para padronizar erros inesperados.

## Segurança
Não devolva stack traces, connection strings ou detalhes internos do banco ao cliente. Registre detalhes técnicos nos logs com cuidado.

## Exercício
Defina códigos de erro para um caso de uso e faça o controller mapear cada código para o status HTTP apropriado.

## Validação
Teste pelo Swagger/OpenAPI os cenários de sucesso, entrada inválida, não encontrado e conflito.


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
