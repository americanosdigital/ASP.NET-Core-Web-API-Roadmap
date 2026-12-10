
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

# Module 04 — Security and Authentication

## Goal
Implement authentication and authorization in the SalesManagement API, protecting endpoints and data with appropriate ASP.NET Core practices. You will study JWT Bearer, roles, claims, refresh tokens, password hashing, CORS, and API security.

## Prerequisites
- Module 01 — Web API Fundamentals.
- Module 02 — Entity Framework Core and SQL Server.
- Module 03 — Clean Architecture.
- A compiling solution and the `SQLRoadmapTrainingDB` database available.

> **Important:** this module continues using `SQLRoadmapTrainingDB`. Inspect the database and plan schema changes before creating tables or altering existing ones. Never store plaintext passwords. Never commit JWT keys, passwords, or connection strings to source control, README files, or application code.

## Reference structure
```text
SalesManagement/
├── src/
│   ├── SalesManagement.Api/
│   ├── SalesManagement.Application/
│   ├── SalesManagement.Domain/
│   └── SalesManagement.Infrastructure/
└── tests/
    └── SalesManagement.UnitTests/
```

## Lessons
1. Authentication and Authorization Fundamentals
2. Password Hashing and Secure Storage
3. JWT Configuration and Token Generation
4. Protecting Endpoints with JWT Bearer
5. Roles, Claims, and Authorization Policies
6. Refresh Tokens and Session Renewal
7. CORS, HTTPS, and Secure Configuration
8. Security Testing and Final Checklist

## Key principles
- Authentication answers “who are you?”; authorization answers “what are you allowed to do?”.
- A signed JWT is not encrypted by default: never put secrets or sensitive data in its payload.
- Use HTTPS, strong keys outside source control, and validate issuer, audience, signature, and expiration.
- Refresh tokens should be random, securely stored (preferably hashed), rotated, and revocable.
- CORS does not replace authentication or authorization.

## Completion checklist
- [ ] Passwords stored using an appropriate password-hashing mechanism.
- [ ] Login issues short-lived tokens with minimal claims.
- [ ] Public and protected endpoints are clearly defined.
- [ ] Roles/policies are enforced server-side.
- [ ] Refresh-token rotation and revocation are implemented.
- [ ] CORS is restricted to required origins.
- [ ] Anonymous, authenticated, and forbidden-access scenarios are tested.
- [ ] `dotnet build` and `dotnet test` succeed.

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
