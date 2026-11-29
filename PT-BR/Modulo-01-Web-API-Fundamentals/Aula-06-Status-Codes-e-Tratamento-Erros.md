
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
# Aula 06 — HTTP Status Codes e Tratamento de Erros

## 1. Objetivo
Aprender a comunicar o resultado de uma requisição por meio dos códigos de status HTTP e retornar erros de forma consistente.

## 2. Categorias de status HTTP
| Faixa | Significado |
|---|---|
| 1xx | Informacional |
| 2xx | Sucesso |
| 3xx | Redirecionamento |
| 4xx | Erro relacionado à requisição do cliente |
| 5xx | Erro no servidor |

## 3. Códigos comuns em APIs
| Código | Significado | Exemplo |
|---|---|---|
| 200 OK | Requisição concluída | Consulta bem-sucedida |
| 201 Created | Recurso criado | Cliente cadastrado |
| 202 Accepted | Requisição aceita para processamento | Processo assíncrono |
| 204 No Content | Sucesso sem corpo de resposta | Atualização ou exclusão |
| 400 Bad Request | Requisição inválida | Dados malformados |
| 401 Unauthorized | Não autenticado | Token ausente ou inválido |
| 403 Forbidden | Sem permissão | Usuário sem acesso |
| 404 Not Found | Recurso não encontrado | ID inexistente |
| 409 Conflict | Conflito com o estado atual | E-mail duplicado |
| 422 Unprocessable Content | Conteúdo não processável semanticamente | Regra de validação, conforme contrato |
| 500 Internal Server Error | Falha inesperada no servidor | Exceção não tratada |

## 4. Retornar status codes em Controllers
Exemplos:

```csharp
return Ok(data);                 // 200
return CreatedAtAction(...);     // 201
return NoContent();              // 204
return BadRequest("Invalid data"); // 400
return Unauthorized();           // 401
return Forbid();                 // 403
return NotFound();               // 404
return Conflict("Duplicate email"); // 409
```

Escolha o código que melhor representa o resultado e mantenha o contrato consistente.

## 5. Erros e informações sensíveis
- Não exponha stack traces, senhas, tokens ou detalhes internos em respostas de produção.
- Registre detalhes técnicos nos logs, com cuidado para não registrar dados sensíveis.
- Retorne mensagens claras e úteis ao consumidor da API.
- Diferencie erros esperados de falhas inesperadas.

## 6. Problem Details
ASP.NET Core oferece suporte a respostas padronizadas no formato Problem Details. Uma configuração inicial pode ser feita em `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddProblemDetails();

var app = builder.Build();

app.UseExceptionHandler();
app.UseStatusCodePages();

app.MapGet("/api/example-error", () =>
    Results.Problem(
        title: "Example error",
        detail: "This endpoint demonstrates a Problem Details response.",
        statusCode: StatusCodes.Status400BadRequest));

app.Run();
```

A disponibilidade e o comportamento exato dos middlewares dependem da configuração do pipeline. Em aplicações reais, configure-os de acordo com o ambiente e teste os formatos de resposta.

## 7. Exercícios
1. Faça uma consulta com ID inexistente e retorne 404.
2. Envie uma requisição inválida e retorne 400.
3. Crie um recurso e confirme 201.
4. Atualize ou exclua um recurso e confirme 204 quando não houver corpo de resposta.
5. Observe como a API representa um erro com Problem Details.

## 8. Checklist
- [ ] Conheço as categorias de status HTTP.
- [ ] Sei quando usar 200, 201, 204, 400, 401, 403, 404, 409 e 500.
- [ ] Evito expor detalhes internos.
- [ ] Conheço o formato Problem Details.

## 9. Próxima aula
Na Aula 07, vamos documentar e testar a API usando OpenAPI e Swagger UI.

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

