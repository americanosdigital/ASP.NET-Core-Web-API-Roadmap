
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

# Module 06 — Deployment and Final Project
# Lesson 02 — Configuration, Environment Variables, and Secrets

## 1. Goal

Keeping configuration outside source code allows the same application to run in different environments without rebuilding it. Secrets such as passwords and keys must be stored securely.

## 2. Configuration example

A safe `appsettings.json` should not contain credentials:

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

ASP.NET Core combines configuration providers. Environment variables can override JSON settings by default. Check the precedence rules for the .NET version used by your project.

## 3. User Secrets for development

From the project directory:

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=MyApiDb;Trusted_Connection=True;TrustServerCertificate=True"
dotnet user-secrets list
```

User Secrets is convenient for local development, but it is **not an encrypted production vault**. Do not commit or share sensitive values.

## 4. Environment variables

Windows PowerShell, current session:

```powershell
$env:ConnectionStrings__DefaultConnection = "Server=...;Database=...;"
$env:ASPNETCORE_ENVIRONMENT = "Development"
dotnet run
```

Linux/macOS:

```bash
export ConnectionStrings__DefaultConnection='Server=...;Database=...;'
export ASPNETCORE_ENVIRONMENT=Development
dotnet run
```

The `__` separator represents `:` in hierarchical configuration keys.

## 5. Strongly typed options

```csharp
public sealed class EmailOptions
{
    public const string SectionName = "Email";
    public string Host { get; init; } = string.Empty;
    public int Port { get; init; }
}
```

Register and validate in `Program.cs`:

```csharp
builder.Services
    .AddOptions<EmailOptions>()
    .Bind(builder.Configuration.GetSection(EmailOptions.SectionName))
    .Validate(options => !string.IsNullOrWhiteSpace(options.Host),
        "Email:Host is required.")
    .ValidateOnStart();
```

Startup validation helps the application fail fast when required configuration is missing or invalid.

## 6. Best practices

- Never commit passwords, tokens, or private keys.
- Use your cloud provider's secret manager or an equivalent vault in production.
- Restrict who can read and change secrets.
- Rotate credentials and document the process.
- Use least-privilege database accounts.
- Never log connection strings or tokens.
- Keep `.env` files out of source control; if needed, commit only a placeholder `.env.example` with no real values.

## 7. Exercise

Configure a local connection string with User Secrets. Add an `EmailOptions` section with validation. Verify that the application fails with a clear message when a required setting is missing.

## References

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
