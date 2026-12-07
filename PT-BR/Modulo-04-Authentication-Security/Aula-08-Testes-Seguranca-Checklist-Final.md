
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

# Aula 08 — Testes de Segurança e Checklist Final

## 1. Objetivos da aula

Nesta aula, vamos validar os mecanismos de segurança implementados nas aulas anteriores do Módulo 04.

O objetivo é verificar se a ASP.NET Core Web API está protegida contra acessos não autorizados, utilização incorreta de tokens, falhas de autenticação e exposição de informações sensíveis.

Ao final, você deverá compreender:

- A diferença entre respostas HTTP 401 e 403.
- Como testar endpoints protegidos.
- Como validar JWTs e permissões.
- Como testar login e renovação de sessão.
- Como escrever testes automatizados de segurança.
- Como utilizar `WebApplicationFactory`.
- Como executar uma revisão final de segurança antes de publicar uma API.

## 2. Por que testar a segurança de uma API?

Uma API pode funcionar corretamente em condições normais e ainda apresentar vulnerabilidades relacionadas à autenticação e autorização.

Por exemplo:

- Um endpoint protegido pode permitir acesso sem token.
- Um usuário pode acessar recursos de outro usuário.
- Um token expirado pode ser aceito indevidamente.
- Um usuário autenticado pode acessar uma funcionalidade sem permissão.
- Um Refresh Token revogado pode continuar sendo utilizado.
- Mensagens de erro podem revelar informações internas.

Testes de segurança ajudam a identificar esses problemas antes que a aplicação seja publicada.

## 3. Entendendo HTTP 401 e HTTP 403

Esses dois códigos são fundamentais para testar a segurança de uma API.

### HTTP 401 — Unauthorized

Indica que a requisição não possui uma autenticação válida.

Exemplos:

- Nenhum token foi enviado.
- O JWT está malformado.
- O JWT expirou.
- A assinatura do token é inválida.

### HTTP 403 — Forbidden

Indica que a identidade foi autenticada, mas não possui autorização para acessar determinado recurso.

Exemplo:

Um usuário autenticado possui a role `User`, mas tenta acessar um endpoint que exige a role `Admin`.

### Comparação

| Situação | Resposta esperada |
|---|---|
| Sem token | 401 |
| Token inválido | 401 |
| Token expirado | 401 |
| Token válido sem permissão | 403 |
| Token válido com permissão | 200, ou outro status esperado |

**Importante:** o código HTTP depende da configuração de autenticação e autorização da aplicação. Os exemplos desta aula consideram uma API que utiliza JWT Bearer e políticas de autorização.

## 4. Configurando endpoints protegidos

Considere uma API com três endpoints:

- Um endpoint público.
- Um endpoint acessível por usuários autenticados.
- Um endpoint exclusivo para administradores.

Exemplo de Controller:

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/security")]
public class SecurityController : ControllerBase
{
    [AllowAnonymous]
    [HttpGet("public")]
    public IActionResult PublicEndpoint()
    {
        return Ok("Public endpoint");
    }

    [Authorize]
    [HttpGet("profile")]
    public IActionResult Profile()
    {
        return Ok("Authenticated user");
    }

    [Authorize(Roles = "Admin")]
    [HttpGet("admin")]
    public IActionResult Admin()
    {
        return Ok("Administrator access");
    }
}
```

### Comportamento esperado

```mermaid
flowchart TD
    A["Requisição recebida"]
    B{"Endpoint público?"}
    C["Permitir acesso"]
    D{"Token válido?"}
    E["401 Unauthorized"]
    F{"Possui permissão?"}
    G["403 Forbidden"]
    H["Permitir acesso"]

    A --> B
    B -->|Sim| C
    B -->|Não| D
    D -->|Não| E
    D -->|Sim| F
    F -->|Não| G
    F -->|Sim| H
```

Esse fluxo representa o comportamento esperado para endpoints protegidos por autenticação e autorização.

## 5. Cenários essenciais de testes

Vamos organizar os principais testes que devem ser realizados.

### Teste 1 — Acesso sem token

Requisição:

```http
GET /api/security/profile HTTP/1.1
Host: localhost:5001
```

Resultado esperado:

```http
HTTP/1.1 401 Unauthorized
```

O endpoint exige autenticação, mas nenhuma credencial foi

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

