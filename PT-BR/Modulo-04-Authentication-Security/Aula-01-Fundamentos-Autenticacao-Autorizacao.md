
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
# Aula 01 — Fundamentos de Autenticação e Autorização

## Objetivos
- Diferenciar autenticação de autorização.
- Entender identidade, sessão, token e permissões.
- Planejar quais rotas da API serão públicas ou protegidas.

## Conceitos
**Autenticação** verifica a identidade de quem faz a requisição. **Autorização** decide se essa identidade pode executar uma ação ou acessar um recurso.

Em uma API REST, o servidor normalmente não mantém uma sessão tradicional para cada cliente. Um token enviado no cabeçalho `Authorization` pode carregar informações de identidade e permissões.

## Fluxo de referência
1. O cliente envia credenciais para o endpoint de login por HTTPS.
2. A API valida as credenciais.
3. A API emite um access token com validade limitada.
4. O cliente envia `Authorization: Bearer <token>` nas requisições protegidas.
5. O middleware valida o token e disponibiliza a identidade para autorização.

## Planejamento de endpoints
Crie uma tabela para sua API:
| Endpoint | Acesso esperado |
|---|---|
| Login | Público |
| Consultar dados públicos | Público, se aplicável |
| Consultar perfil | Usuário autenticado |
| Operação administrativa | Role/policy específica |

Não use apenas a interface do frontend para esconder botões: a autorização deve ser aplicada no servidor.

## Exercício
Liste os endpoints atuais de SalesManagement e classifique cada um como público, autenticado ou restrito por função. Justifique cada decisão.

## Validação
Explique a diferença entre responder `401 Unauthorized` (credenciais ausentes/inválidas) e `403 Forbidden` (identidade autenticada sem permissão).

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
