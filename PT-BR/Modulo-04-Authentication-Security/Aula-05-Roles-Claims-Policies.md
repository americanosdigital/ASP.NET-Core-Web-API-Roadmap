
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

# Módulo 04 — Segurança e Autenticação
# Aula 05 — Roles, Claims e Políticas de Autorização

## Claims
Uma claim é uma informação sobre a identidade, por exemplo `sub` (identificador), `name` ou uma permissão. O servidor deve emitir claims confiáveis após validar a identidade.

## Roles
Roles agrupam usuários por função, como `Administrator` ou `SalesManager`. Elas são úteis para permissões mais amplas, mas não substituem uma política de autorização bem definida.

Exemplo:
```csharp
[Authorize(Roles = "Administrator")]
[HttpDelete("{id:int}")]
public IActionResult Delete(int id) => NoContent();
```

## Policies
Políticas permitem expressar requisitos mais claros:
```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanManageCustomers",
        policy => policy.RequireClaim("permission", "customers.manage"));
});
```
Aplicação:
```csharp
[Authorize(Policy = "CanManageCustomers")]
```

## Princípio do menor privilégio
Conceda somente as permissões necessárias. Não confie em roles ou claims recebidas diretamente do cliente; elas devem vir de fonte confiável e ser assinadas no token pelo servidor.

## Exercício
Defina uma policy para leitura de clientes e outra para gerenciamento. Proteja os endpoints correspondentes e teste usuário sem permissão.

## Validação
Confirme que o usuário autenticado sem a claim exigida recebe `403`, não acesso concedido.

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
