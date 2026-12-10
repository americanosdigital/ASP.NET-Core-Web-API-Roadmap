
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

# Module 04 — Authentication and Security
# Lesson 03 — JWT Configuration and Generation

## What is a JWT?
A JSON Web Token is a compact format for carrying claims. A signed JWT lets the recipient verify integrity and issuer, but its payload is normally readable by anyone holding the token. Never include passwords, signing secrets, personal identity documents, or other sensitive information.

## Configuration
Typical settings include:
- `Issuer`: the token issuer.
- `Audience`: the intended recipient.
- `SecretKey`: a strong, protected signing key.
- `AccessTokenMinutes`: a short access-token lifetime.

Do not store the real signing key in a version-controlled `appsettings.json`. Use Secret Manager during development and a secret vault or protected environment variables during deployment. A non-secret configuration example:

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
Include only what the API needs, such as the user identifier, username, and roles. Avoid sensitive data. Claims must be issued by a trusted server after identity verification.

## Token generation
Use `System.IdentityModel.Tokens.Jwt` and `Microsoft.IdentityModel.Tokens` to create and sign tokens. Select a strong supported algorithm, use UTC expiration, and issue consistent claims. Never let the client choose the signing algorithm or key.

## Exercise
Create a typed JWT options class and a token-generation service in the appropriate application layer. Inject configuration through `IOptions<JwtOptions>`.

## Validation
Decode a test token and inspect issuer, audience, expiration, and claims. Remember: decoding a token is not the same as validating its signature.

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

