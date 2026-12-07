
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
# Aula 02 — Hash de Senhas e Armazenamento Seguro

## Regra essencial
Nunca armazene senhas em texto puro e nunca tente “criptografar para depois descriptografar” senhas de usuários. Senhas devem ser processadas com um algoritmo próprio para password hashing, com salt e custo computacional apropriado.

## ASP.NET Core Identity
Para aplicações ASP.NET Core, prefira ASP.NET Core Identity quando o cenário exigir gerenciamento de usuários, hashing, políticas de senha, lockout, tokens e integração madura.

Se estiver implementando apenas um exercício didático, use `IPasswordHasher<TUser>` em vez de inventar um algoritmo:
```csharp
var hasher = new PasswordHasher<ApplicationUser>();
var hash = hasher.HashPassword(user, password);

var verification = hasher.VerifyHashedPassword(user, hash, suppliedPassword);
var valid = verification != PasswordVerificationResult.Failed;
```
O exemplo é ilustrativo; configure Identity e o modelo de usuário conforme a arquitetura do projeto. Não registre a senha nem o hash em logs.

## Boas práticas
- Use senhas longas e bloqueie senhas conhecidas como comprometidas quando possível.
- Aplique rate limiting e proteção contra tentativas automatizadas no login.
- Considere lockout com cuidado para evitar abuso de bloqueio.
- Não envie senhas por e-mail nem as inclua em mensagens de erro.
- Use HTTPS em todo o fluxo de credenciais.

## Exercício
Implemente o serviço responsável por criar e verificar hashes usando Identity. Escreva testes para senha correta e incorreta.

## Validação
Confirme que o banco armazena somente o hash e os metadados necessários, nunca a senha original.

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
