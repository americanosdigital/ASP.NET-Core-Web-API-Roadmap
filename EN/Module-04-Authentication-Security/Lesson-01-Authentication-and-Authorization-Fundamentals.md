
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
# Lesson 01 — Authentication and Authorization Fundamentals

## Learning objectives
- Distinguish authentication from authorization.
- Understand identity, sessions, tokens, and permissions.
- Classify API endpoints as public or protected.

## Core concepts
**Authentication** verifies who is making a request. **Authorization** determines whether that identity may perform an action or access a resource.

In a REST API, a bearer token sent in the `Authorization` header commonly carries identity and permission claims. The API must validate the token before using those claims.

## Reference flow
1. The client sends credentials to the login endpoint over HTTPS.
2. The API validates the credentials.
3. The API issues a short-lived access token.
4. The client sends `Authorization: Bearer <token>` to protected endpoints.
5. Authentication middleware validates the token; authorization evaluates access rules.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as ASP.NET Core API
    C->>A: POST /login (HTTPS)
    A-->>C: Access token
    C->>A: Request + Bearer token
    A->>A: Validate token and permissions
    A-->>C: Protected resource or 401/403
```

## Endpoint planning
| Endpoint | Expected access |
|---|---|
| Login | Public |
| Public information | Public, when applicable |
| User profile | Authenticated user |
| Administrative operation | Specific role or policy |

Do not rely on hiding buttons in the frontend. Enforce authorization on the server.

## Exercise
List the Sales Management API endpoints and classify each as public, authenticated, or restricted by role/policy. Explain each decision.

## Validation
Explain the difference between `401 Unauthorized` (missing or invalid authentication) and `403 Forbidden` (authenticated identity without the required permission).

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

