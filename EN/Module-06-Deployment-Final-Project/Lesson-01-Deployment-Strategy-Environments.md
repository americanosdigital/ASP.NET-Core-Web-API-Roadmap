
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
# Lesson 01 — Deployment Strategy and Environments

## 1. Goal

Deployment is the process of making an application version available in an environment where it can be used. It is more than copying files: it includes build, tests, configuration, database changes, security, monitoring, and recovery.

## 2. Environments

| Environment | Purpose | Data |
|---|---|---|
| Development | Local development | Synthetic data |
| Test | Automated and integration tests | Isolated data |
| Staging | Production-like validation | Masked or synthetic data |
| Production | Real usage | Protected real data |

Each environment should have its own configuration. Do not use real personal data in test environments without an appropriate legal basis, safeguards, and authorization.

## 3. Delivery flow

```mermaid
flowchart TD
    A[Code change] --> B[Pull request]
    B --> C[Build]
    C --> D[Automated tests]
    D --> E{All checks pass?}
    E -- No --> F[Fix issues]
    F --> B
    E -- Yes --> G[Create artifact or image]
    G --> H[Staging]
    H --> I[Validation]
    I --> J[Production]
    J --> K[Monitoring]
```

## 4. Build and publish

```bash
dotnet restore
dotnet build --configuration Release --no-restore
dotnet test --configuration Release --no-build
dotnet publish --configuration Release --output ./publish
```

Run these commands from the solution directory or adjust paths to the correct project. In multi-project repositories, explicitly specify the `.sln` or `.csproj`.

## 5. Deployment strategies

- **Recreate:** stops the current version and starts the new one. Simple, but may cause downtime.
- **Rolling:** gradually replaces instances.
- **Blue-green:** keeps two environments and switches traffic after validation.
- **Canary:** sends a small portion of traffic to the new version before increasing it.

Choose based on infrastructure, budget, and downtime tolerance.

## 6. Database changes and migrations

Plan database changes together with application releases. Avoid automatically applying production migrations at startup without considering concurrency, permissions, impact, and rollback.

A controlled approach is to generate a reviewable SQL script:

```bash
dotnet ef migrations script --idempotent --output migration.sql
```

Review the script, take a backup when appropriate, and apply it through an authorized process. For breaking changes, consider expand-and-contract: add compatible structures first, migrate usage, and remove old structures only later.

## 7. Exercise

1. Draw your project's delivery flow.
2. Identify configuration differences between Development, Staging, and Production.
3. Describe your database backup and recovery approach.
4. Choose a deployment strategy and explain why.

## References

- [ASP.NET Core — Environments](https://learn.microsoft.com/aspnet/core/fundamentals/environments)
- [EF Core — Applying migrations](https://learn.microsoft.com/ef/core/managing-schemas/migrations/applying)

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
