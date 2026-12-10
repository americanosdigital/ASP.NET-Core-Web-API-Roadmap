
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

# Módulo 06 — Deployment e Projeto Final
# Aula 02 — Configuração, Variáveis de Ambiente e Segredos

## 1. Objetivo

Separar configurações do código permite executar a mesma aplicação em ambientes diferentes sem recompilar para cada ambiente. Segredos, como senhas e chaves, precisam de armazenamento protegido.

## 2. Ordem de configuração

O ASP.NET Core combina provedores de configuração. Por padrão, variáveis de ambiente podem sobrescrever valores de `appsettings.json`. Consulte a documentação da versão do .NET utilizada para confirmar a precedência aplicável ao seu projeto.

Exemplo de `appsettings.json` sem credenciais:

```json
{
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": ""
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
```

## 3. User Secrets no desenvolvimento

Na pasta do projeto:

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=MyApiDb;Trusted_Connection=True;TrustServerCertificate=True"
dotnet user-secrets list
```

User Secrets facilita o desenvolvimento local, mas **não é um cofre criptografado para produção**. Não versione o arquivo de secrets nem compartilhe valores sensíveis.

## 4. Variáveis de ambiente

No Windows PowerShell, para a sessão atual:

```powershell
$env:ConnectionStrings__DefaultConnection = "Server=...;Database=...;"
$env:ASPNETCORE_ENVIRONMENT = "Development"
dotnet run
```

No Linux/macOS:

```bash
export ConnectionStrings__DefaultConnection='Server=...;Database=...;'
export ASPNETCORE_ENVIRONMENT=Development
dotnet run
```

O separador `__` representa `:` em chaves hierárquicas de configuração.

## 5. Leitura tipada com Options

```csharp
public sealed class EmailOptions
{
    public const string SectionName = "Email";
    public string Host { get; init; } = string.Empty;
    public int Port { get; init; }
}
```

Registro no `Program.cs`:

```csharp
builder.Services
    .AddOptions<EmailOptions>()
    .Bind(builder.Configuration.GetSection(EmailOptions.SectionName))
    .Validate(options => !string.IsNullOrWhiteSpace(options.Host),
        "Email:Host é obrigatório.")
    .ValidateOnStart();
```

A validação antecipada ajuda a falhar rapidamente quando uma configuração essencial está ausente ou inválida.

## 6. Boas práticas

- Nunca coloque senhas, tokens ou chaves privadas no Git.
- Use um secret manager do provedor de nuvem ou cofre equivalente em produção.
- Restrinja quem pode ler e alterar segredos.
- Faça rotação de credenciais e documente o procedimento.
- Use permissões mínimas para a conta do banco.
- Não registre connection strings ou tokens nos logs.
- Mantenha `.env` fora do repositório; inclua apenas um `.env.example` sem valores reais, se necessário.

## 7. Exercício

Configure uma connection string local usando User Secrets. Depois, configure uma opção `EmailOptions` com validação. Comprove que a aplicação falha com mensagem clara quando uma configuração obrigatória estiver ausente.

## Referências

- [Configuration in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/)
- [Safe storage of app secrets in development](https://learn.microsoft.com/aspnet/core/security/app-secrets)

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
