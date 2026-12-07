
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
# Aula 06 — Refresh Tokens e Renovação de Sessão

## Access token x refresh token
- **Access token:** curta duração, enviado para acessar recursos protegidos.
- **Refresh token:** credencial de maior duração usada apenas para solicitar um novo par de tokens.

Refresh token não deve ser tratado como access token nem enviado em todas as chamadas da API.

## Requisitos de segurança
- Gere refresh tokens criptograficamente aleatórios.
- Armazene preferencialmente somente o hash do refresh token.
- Associe-o ao usuário, expiração, criação, revogação e eventual substituição.
- Faça rotação: ao usar um refresh token, invalide-o e emita outro.
- Detecte reutilização de token revogado e invalide a família de tokens/sessão conforme a estratégia.
- Ofereça logout/revogação.

## Fluxo simplificado
1. Login emite access token curto e refresh token.
2. Cliente usa access token nas APIs.
3. Quando expirar, cliente envia refresh token ao endpoint próprio.
4. API valida hash, expiração e status; revoga o token anterior.
5. API emite novo access token e novo refresh token.

## Armazenamento no cliente
Para aplicações web, avalie cuidadosamente o armazenamento. Cookies `HttpOnly`, `Secure` e `SameSite` podem reduzir exposição a JavaScript, mas exigem proteção contra CSRF e configuração adequada. Evite guardar tokens duradouros em `localStorage` sem análise de risco.

## Exercício
Desenhe o modelo de persistência de refresh tokens e implemente rotação/revogação. Não faça mudanças no banco compartilhado antes de revisar o esquema e preparar migration.

## Validação
Teste token expirado, revogado, reutilizado e válido. Confirme que um refresh token usado não pode ser usado novamente.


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

