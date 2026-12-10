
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
# Lesson 06 — Refresh Tokens and Session Renewal

## Access token vs. refresh token
- **Access token:** short-lived credential sent to access protected resources.
- **Refresh token:** longer-lived credential used only to request a new token pair.

A refresh token is not an access token and should not be sent with every API request.

## Security requirements
- Generate refresh tokens using a cryptographically secure random number generator.
- Prefer storing only a hash of each refresh token.
- Associate it with the user, expiration, creation time, revocation status, and replacement token.
- Rotate tokens: when one is used, invalidate it and issue a replacement.
- Detect reuse of a revoked token and revoke the token family/session according to the chosen design.
- Provide logout and revocation capabilities.

## Simplified flow
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    C->>A: Login credentials
    A-->>C: Short-lived access + refresh token
    C->>A: API request with access token
    A-->>C: Protected response
    C->>A: Refresh token after access expiry
    A->>A: Validate, revoke old token, rotate
    A-->>C: New access + refresh token
```

1. Login issues an access token and a refresh token.
2. The client uses the access token with API requests.
3. When it expires, the client sends the refresh token to a dedicated endpoint.
4. The API validates its hash, expiration, and status, then revokes the old token.
5. The API issues a new access token and refresh token.

## Client-side storage
For web applications, assess storage carefully. `HttpOnly`, `Secure`, and `SameSite` cookies can reduce JavaScript exposure, but require appropriate CSRF protection and configuration. Avoid storing long-lived tokens in `localStorage` without a documented risk assessment.

## Exercise
Design a refresh-token persistence model and implement rotation and revocation. Review the existing shared database schema before proposing migrations or making schema changes.

## Validation
Test valid, expired, revoked, and reused refresh tokens. Confirm that a refresh token cannot be used more than once. Production implementations also need transaction/concurrency handling and a complete token-family revocation strategy.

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

