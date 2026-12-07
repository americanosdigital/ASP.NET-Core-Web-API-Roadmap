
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

# Aula 07 — CORS, HTTPS e Segurança de Configuração

## 1. Objetivos da aula

Nesta aula, vamos aprender a proteger uma ASP.NET Core Web API por meio de configurações de segurança relacionadas à comunicação HTTP, acesso entre origens e gerenciamento de informações sensíveis.

Ao final, você deverá compreender:

- O funcionamento do CORS.
- Como configurar políticas de CORS no ASP.NET Core.
- A importância do HTTPS e do TLS.
- Como configurar redirecionamento HTTP para HTTPS.
- Como utilizar HSTS em produção.
- Como armazenar segredos e configurações sensíveis.
- Como aplicar boas práticas de segurança em uma API.

## 2. O que é CORS?

CORS significa Cross-Origin Resource Sharing.

É um mecanismo de segurança implementado pelos navegadores que permite controlar quais origens podem acessar e ler respostas de uma aplicação web hospedada em outra origem.

Uma origem é definida pela combinação de:

- Protocolo (HTTP ou HTTPS).
- Domínio ou endereço IP.
- Porta.

Por exemplo:

```text
Frontend:
https://app.example.com

API:
https://api.example.com
```

Embora os dois endereços pertençam ao mesmo domínio principal, são origens diferentes porque possuem hosts diferentes.

### Exemplo de comunicação

```mermaid
flowchart TD
    A["Frontend Angular<br/>https://app.example.com"]
    B["ASP.NET Core Web API<br/>https://api.example.com"]
    C["Política CORS"]
    D["Resposta permitida"]
    E["Resposta bloqueada pelo navegador"]

    A --> B
    B --> C
    C -->|Origem autorizada| D
    C -->|Origem não autorizada| E
```

**Importante:** CORS não é autenticação nem autorização. Ele não impede que ferramentas como Postman, aplicações backend ou scripts façam requisições diretamente à API.

O CORS controla principalmente o acesso às respostas por código executado em navegadores.

## 3. Configurando CORS no ASP.NET Core

Vamos configurar uma política que permita a comunicação entre um frontend e uma API.

### Exemplo de configuração no Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendPolicy", policy =>
    {
        policy
            .WithOrigins("https://app.example.com")
            .AllowAnyHeader()
            .AllowAnyMethod();
    });
});

var app = builder.Build();

app.UseHttpsRedirection();

app.UseCors("FrontendPolicy");

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();

app.Run();
```

Substitua `https://app.example.com` pela origem real do frontend.

### Entendendo os métodos

| Método | Finalidade |
|---|---|
| `WithOrigins()` | Define as origens permitidas |
| `AllowAnyHeader()` | Permite cabeçalhos HTTP |
| `AllowAnyMethod()` | Permite métodos HTTP |
| `AllowCredentials()` | Permite credenciais em requisições cross-origin |
| `WithMethods()` | Define métodos específicos |
| `WithHeaders()` | Define cabeçalhos específicos |

### Configurando métodos e cabeçalhos específicos

Em produção, é recomendável permitir somente o necessário.

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendPolicy", policy =>
    {
        policy
            .WithOrigins("https://app.example.com")
            .WithMethods("GET", "POST", "PUT", "DELETE")
            .WithHeaders("Content-Type", "Authorization");
    });
});
```

### CORS com credenciais

Se a aplicação utiliza cookies de autenticação ou outras credenciais cross-origin, pode ser necessário utilizar `AllowCredentials()`.

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendPolicy", policy =>
    {
        policy
            .WithOrigins("https://app.example.com")
            .AllowAnyHeader()
            .AllowAnyMethod()
            .AllowCredentials();
    });
});
```

**Atenção:** não combine `AllowAnyOrigin()` com `AllowCredentials()`. Quando credenciais são necessárias, especifique explicitamente as origens confiáveis.

Também configure proteção contra CSRF quando utilizar cookies enviados automaticamente pelo navegador.

## 4. O que é uma requisição Preflight?

Em determinadas situações, o navegador envia uma requisição preliminar chamada Preflight antes da requisição principal.

Essa verificação utiliza o método HTTP `OPTIONS`.

Por exemplo, uma requisição que utiliza `Authorization` ou um método como `PUT` pode exigir essa verificação.

### Exemplo de requisição Preflight

```http
OPTIONS /api/users HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: authorization, content-type
```

A API responde com cabeçalhos indicando quais origens, métodos e cabeçalhos estão autorizados.

Exemplo ilustrativo:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT
Access-Control-Allow-Headers: authorization, content-type
```

### Fluxo do Preflight

```mermaid
sequenceDiagram
    participant B as Browser
    participant API as ASP.NET Core API

    B->>API: OPTIONS /api/users
    Note over B,API: Verificação CORS
    API-->>B: Access-Control-Allow-Origin
    B->>API: PUT /api/users
    API-->>B: Resposta da API
```

O navegador decide se pode liberar a resposta ao código frontend conforme os cabeçalhos recebidos.

Nem todas as requisições CORS geram Preflight. Requisições consideradas simples podem ser enviadas diretamente.

## 5. O que é HTTPS?

HTTPS significa Hypertext Transfer Protocol Secure.

É a versão segura do HTTP, que utiliza TLS (Transport Layer Security) para proteger a comunicação entre cliente e servidor.

O TLS oferece:

- Confidencialidade: protege os dados transmitidos.
- Integridade: ajuda a detectar alterações nos dados.
- Autenticação do servidor: permite verificar a identidade do servidor por meio de certificados digitais.

### HTTP x HTTPS

| Característica | HTTP | HTTPS |
|---|---|---|
| Criptografia | Não | Sim, com TLS |
| Proteção dos dados | Limitada | Proteção durante a transmissão |
| Certificado TLS | Não obrigatório | Necessário |
| Uso em produção | Não recomendado para dados sensíveis | Recomendado |

### Fluxo simplificado

```mermaid
flowchart LR
    A["Cliente"]
    B["Conexão TLS"]
    C["Servidor ASP.NET Core"]

    A -->|"HTTPS"| B
    B -->|"Dados protegidos"| C
```

**Importante:** HTTPS protege os dados durante o transporte, mas não substitui autenticação, autorização, validação de entrada ou outras medidas de segurança.

## 6. Configurando HTTPS no ASP.NET Core

Em um projeto ASP.NET Core, podemos utilizar o redirecionamento automático de HTTP para HTTPS.

No `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

var app = builder.Build();

app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

app.Run();
```

Com essa configuração, requisições HTTP podem ser redirecionadas para HTTPS conforme a configuração de hospedagem e a disponibilidade da porta HTTPS.

### Configuração do certificado de desenvolvimento

O .NET disponibiliza um certificado de desenvolvimento para aplicações locais.

No terminal:

```bash
dotnet dev-certs https --check
```

Para confiar no certificado de desenvolvimento, quando necessário:

```bash
dotnet dev-certs https --trust
```

Esses comandos são destinados ao ambiente de desenvolvimento. Em produção, utilize certificados válidos e gerenciados adequadamente.

## 7. Configurando HSTS

HSTS significa HTTP Strict Transport Security.

É uma política que informa ao navegador que ele deve utilizar HTTPS para acessar determinado domínio durante um período definido.

No ASP.NET Core:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHsts(options =>
{
    options.MaxAge = TimeSpan.FromDays(30);
    options.IncludeSubDomains = false;
});

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseHsts();
}

app.UseHttpsRedirection();

app.MapControllers();

app.Run();
```

### Principais propriedades

| Propriedade | Descrição |
|---|---|
| `MaxAge` | Tempo durante o qual o navegador deve aplicar a política |
| `IncludeSubDomains` | Estende a política aos subdomínios |
| `Preload` | Indica intenção de participar da lista de preload |

**Atenção:** habilite `IncludeSubDomains` e considere `Preload` somente depois de confirmar que todos os subdomínios suportam HTTPS. Uma configuração incorreta pode tornar serviços inacessíveis pelo navegador.

Se a aplicação estiver atrás de um proxy reverso, configure corretamente os Forwarded Headers e confie somente nos proxies conhecidos. Caso contrário, o servidor pode interpretar incorretamente o protocolo original da requisição.

## 8. Segurança de configuração e gerenciamento de segredos

Aplicações normalmente precisam armazenar informações como:

- Chaves de assinatura JWT.
- Strings de conexão com banco de dados.
- Senhas de serviços externos.
- Credenciais de integração.
- Chaves de APIs de terceiros.

Essas informações não devem ser publicadas no GitHub nem inseridas diretamente no código-fonte.

### Exemplo do que NÃO fazer

```csharp
var connectionString =
    "Server=localhost;Database=SQLRoadmapTrainingDB;User Id=sa;Password=MinhaSenha123;";
```

Esse exemplo é inadequado porque expõe uma credencial diretamente no código.

### Alternativa: utilizar configuração externa

O ASP.NET Core permite recuperar configurações utilizando `IConfiguration`.

```csharp
var builder = WebApplication.CreateBuilder(args);

var connectionString =
    builder.Configuration.GetConnectionString("DefaultConnection");

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));
```

A aplicação pode obter essa configuração de diferentes fontes, dependendo do ambiente.

## 9. Utilizando User Secrets no desenvolvimento

User Secrets permite armazenar informações sensíveis fora do diretório do projeto durante o desenvolvimento.

Primeiro, inicialize o armazenamento:

```bash
dotnet user-secrets init
```

Adicione uma string de conexão:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=SQLRoadmapTrainingDB;Trusted_Connection=True;TrustServerCertificate=True;"
```

Para consultar os segredos:

```bash
dotnet user-secrets list
```

Para remover um segredo:

```bash
dotnet user-secrets remove "ConnectionStrings:DefaultConnection"
```

No `Program.cs`, o ASP.NET Core pode carregar os User Secrets automaticamente no ambiente de desenvolvimento quando o projeto está configurado para utilizá-los.

**Importante:** User Secrets não são criptografados e não devem ser considerados um cofre seguro para produção. São uma ferramenta de conveniência para desenvolvimento local.

## 10. Utilizando variáveis de ambiente

Em ambientes publicados, variáveis de ambiente podem ser utilizadas para fornecer configurações à aplicação.

Exemplo no Windows PowerShell:

```powershell
$env:ConnectionStrings__DefaultConnection = "Server=SERVER;Database=MyDatabase;..."
```

Exemplo no Linux:

```bash
export ConnectionStrings__DefaultConnection="Server=SERVER;Database=MyDatabase;..."
```

O ASP.NET Core utiliza dois underscores (`__`) para representar separadores de hierarquia nas chaves de configuração.

Por exemplo:

```text
ConnectionStrings__DefaultConnection
```

Representa:

```text
ConnectionStrings:DefaultConnection
```

Para produção, prefira um gerenciador de segredos apropriado, como Azure Key Vault ou o serviço equivalente da infraestrutura utilizada.

## 11. Separando configurações por ambiente

O ASP.NET Core permite utilizar arquivos diferentes conforme o ambiente.

Estrutura comum:

```text
MyWebApi/
│
├── appsettings.json
├── appsettings.Development.json
├── appsettings.Staging.json
├── appsettings.Production.json
│
├── Program.cs
└── MyWebApi.csproj
```

Exemplo de `appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  },
  "AllowedHosts": "*"
}
```

Exemplo de `appsettings.Development.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug"
    }
  }
}
```

O ambiente pode ser definido pela variável:

```text
ASPNETCORE_ENVIRONMENT=Development
```

Em produção:

```text
ASPNETCORE_ENVIRONMENT=Production
```

Os arquivos de configuração não devem conter segredos reais. Valores sensíveis devem vir de fontes externas e seguras.

## 12. Outras práticas importantes de segurança

Além de CORS, HTTPS e gerenciamento de segredos, uma API deve considerar outras proteções.

### Rate Limiting

Limita a quantidade de requisições recebidas em determinado intervalo.

É especialmente útil em endpoints como:

- Login.
- Recuperação de senha.
- Renovação de Refresh Tokens.
- Endpoints públicos sujeitos a abuso.

Exemplo básico:

```csharp
using System.Threading.RateLimiting;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("LoginPolicy", limiter =>
    {
        limiter.PermitLimit = 5;
        limiter.Window = TimeSpan.FromMinutes(1);
        limiter.QueueLimit = 0;
    });
});

var app = builder.Build();

app.UseRateLimiter();

app.MapPost("/api/auth/login", () =>
{
    return Results.Ok("Login endpoint");
})
.RequireRateLimiting("LoginPolicy");

app.Run();
```

Esse é um exemplo didático de limitação por janela fixa. Em produção, a política deve considerar identidade, IP, infraestrutura distribuída e possibilidade de abuso. O rate limiting não substitui controles de autenticação ou proteção contra ataques de força bruta.

### Validação de entrada

Valide os dados recebidos pela API para evitar entradas inválidas ou maliciosas.

Considere utilizar:

- Data Annotations.
- FluentValidation.
- Validações específicas de domínio.
- Limites de tamanho para requisições.

### Tratamento de erros

Não exponha detalhes internos da aplicação aos clientes.

Utilize respostas consistentes e, em produção, habilite tratamento centralizado de exceções com mensagens apropriadas.

### Logging seguro

Nunca registre diretamente:

- Senhas.
- Access Tokens.
- Refresh Tokens.
- Cabeçalhos `Authorization`.
- Chaves privadas.
- Strings de conexão com credenciais.

Registre informações suficientes para diagnóstico sem expor dados sensíveis.

## 13. Exercício prático

Configure a segurança da sua ASP.NET Core Web API.

### Parte 1 — CORS

1. Identifique a origem do frontend.
2. Crie uma política de CORS.
3. Permita somente a origem necessária.
4. Configure métodos e cabeçalhos permitidos.
5. Teste uma origem autorizada e outra não autorizada.

### Parte 2 — HTTPS

1. Verifique o certificado HTTPS de desenvolvimento.
2. Configure `UseHttpsRedirection()`.
3. Configure HSTS para produção.
4. Verifique o comportamento da API em HTTP e HTTPS.

### Parte 3 — Configuração e segredos

1. Remova credenciais do código-fonte.
2. Configure User Secrets.
3. Armazene a string de conexão fora do repositório.
4. Separe configurações de desenvolvimento e produção.
5. Verifique se nenhum segredo foi publicado no Git.

### Parte 4 — Proteções adicionais

1. Configure Rate Limiting no endpoint de login.
2. Revise as validações dos endpoints.
3. Verifique o tratamento de erros.
4. Revise os logs para evitar exposição de dados sensíveis.

## 14. Testes e validação

Utilize Swagger, Scalar, Postman e um navegador para validar os resultados.

| Cenário | Resultado esperado |
|---|---|
| Origem autorizada | Navegador permite acesso à resposta |
| Origem não autorizada | Navegador bloqueia o acesso à resposta |
| Requisição Preflight válida | API responde com os cabeçalhos CORS apropriados |
| Acesso HTTP | Redirecionamento para HTTPS, conforme configuração |
| Certificado inválido | Cliente apresenta alerta ou rejeita a conexão |
| Segredo ausente | Aplicação identifica configuração inválida |
| Login com excesso de requisições | Rate Limiting limita novas requisições |
| Endpoint protegido sem autenticação | Acesso negado |

**Observação:** um teste com Postman não reproduz a política CORS aplicada pelo navegador. Para validar CORS corretamente, utilize um frontend executado em uma origem diferente da API.

## 15. Critérios de conclusão

Antes de finalizar esta aula, confirme que você consegue:

- [ ] Explicar o funcionamento do CORS.
- [ ] Configurar políticas de CORS no ASP.NET Core.
- [ ] Entender e testar requisições Preflight.
- [ ] Explicar a importância de HTTPS e TLS.
- [ ] Configurar redirecionamento HTTPS.
- [ ] Configurar HSTS em produção.
- [ ] Utilizar User Secrets no desenvolvimento.
- [ ] Utilizar variáveis de ambiente e secret managers.
- [ ] Separar configurações por ambiente.
- [ ] Aplicar Rate Limiting e logging seguro.

## 16. Referências oficiais

- [Microsoft — Enable Cross-Origin Requests (CORS)](https://learn.microsoft.com/en-us/aspnet/core/security/cors)
- [Microsoft — Enforce HTTPS in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/enforcing-ssl)
- [Microsoft — Secret Manager](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets)
- [Microsoft — Configuration in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration)
- [Microsoft — Rate Limiting Middleware](https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit)
- [OWASP — Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
- [OWASP — Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

## Resultado esperado

Ao concluir esta aula, você deverá ser capaz de configurar uma ASP.NET Core Web API com políticas adequadas de CORS, comunicação HTTPS, gerenciamento seguro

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
