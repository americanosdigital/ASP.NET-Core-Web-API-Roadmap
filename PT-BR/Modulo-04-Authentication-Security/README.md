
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

## Objetivo
Implementar autenticação e autorização na API SalesManagement, protegendo endpoints e dados com práticas adequadas do ASP.NET Core. Você estudará JWT Bearer, roles, claims, refresh tokens, hash de senhas, CORS e segurança de APIs.

## Pré-requisitos
- Módulo 01 — Fundamentos da Web API.
- Módulo 02 — Entity Framework Core e SQL Server.
- Módulo 03 — Clean Architecture.
- Solução compilando e banco `SQLRoadmapTrainingDB` disponível.

> **Importante:** este módulo continua usando `SQLRoadmapTrainingDB`. Antes de criar tabelas ou alterar o esquema, inspecione o banco e planeje a mudança. Não armazene senhas em texto puro. Nunca coloque chaves JWT, senhas ou connection strings em commits, README ou código-fonte.

## Estrutura de referência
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

## Aulas
1. Fundamentos de autenticação e autorização
2. Hash de senhas e armazenamento seguro
3. Configuração e geração de JWT
4. Protegendo endpoints com JWT Bearer
5. Roles, claims e políticas de autorização
6. Refresh tokens e renovação de sessão
7. CORS, HTTPS e segurança de configuração
8. Testes de segurança e checklist final

## Princípios importantes
- Autenticação responde “quem é você?”; autorização responde “o que você pode fazer?”.
- JWT assinado não é criptografado por padrão: não coloque segredos ou dados sensíveis no payload.
- Use HTTPS, chaves fortes fora do repositório e validação de issuer, audience, assinatura e expiração.
- Refresh tokens devem ser aleatórios, armazenados de forma segura (preferencialmente como hash), rotacionados e revogáveis.
- CORS não substitui autenticação nem autorização.

## Critérios de conclusão
- [ ] Senhas armazenadas com hash apropriado.
- [ ] Login emite token com expiração curta e claims mínimas.
- [ ] Endpoints protegidos e endpoints públicos claramente definidos.
- [ ] Roles/policies aplicadas no servidor.
- [ ] Refresh token com rotação e revogação.
- [ ] CORS restrito às origens necessárias.
- [ ] Testes de acesso anônimo, autenticado e não autorizado executados.
- [ ] `dotnet build` e `dotnet test` concluídos.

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
