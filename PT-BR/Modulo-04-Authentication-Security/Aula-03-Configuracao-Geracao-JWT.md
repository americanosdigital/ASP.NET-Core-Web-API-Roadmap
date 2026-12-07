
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
# Aula 03 — Configuração e Geração de JWT

## O que é JWT
JSON Web Token é um formato compacto para transportar claims. Um JWT assinado permite verificar integridade e emissor, mas o conteúdo do payload normalmente pode ser lido por quem possui o token. Não inclua senha, segredo, documento pessoal ou informação sensível.

## Configurações
A configuração pode incluir:
- `Issuer`: quem emite o token.
- `Audience`: para quem o token foi emitido.
- `SecretKey`: chave de assinatura forte e protegida.
- `AccessTokenMinutes`: duração curta do access token.

Não coloque a chave real em `appsettings.json` versionado. Use Secret Manager em desenvolvimento e um cofre de segredos/variáveis protegidas no ambiente de implantação.

Exemplo de configuração não secreta:
```json
{
  "Jwt": {
    "Issuer": "SalesManagement",
    "Audience": "SalesManagement.Client",
    "AccessTokenMinutes": 10
  }
}
```

## Claims
Inclua apenas o necessário, como identificador do usuário, nome de usuário e roles. Evite dados sensíveis.

## Geração
Use as APIs `System.IdentityModel.Tokens.Jwt` e `Microsoft.IdentityModel.Tokens` para criar e assinar tokens. Defina algoritmo forte e compatível, expiração UTC e claims coerentes. Nunca aceite algoritmo ou chave escolhidos livremente pelo cliente.

## Exercício
Crie uma classe de opções tipada para Jwt e um serviço de geração de tokens na camada apropriada. Injete as opções via `IOptions<JwtOptions>`.

## Validação
Decodifique um token de teste e confira issuer, audience, expiração e claims. Lembre-se: decodificar não significa validar assinatura.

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
