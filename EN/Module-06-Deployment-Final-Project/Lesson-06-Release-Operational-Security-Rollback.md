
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
# Lesson 06 — Release, Operational Security, and Rollback

## 1. Goal

A secure API release controls who can deploy versions, protects the environment, validates the rollout, and provides a way to recover a stable version.

## 2. Pre-release checklist

- Release build completed.
- Automated tests passed.
- Dependencies and images updated.
- Secrets configured in secure storage.
- HTTPS enabled at the entry point.
- CORS limited to required origins.
- Authentication and authorization verified.
- Rate limiting configured for expected traffic.
- Logs and health checks available.
- Backup and recovery plan defined.
- Database migrations reviewed and approved.
- Rollback plan documented.

## 3. Release process

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant CI as Pipeline
    participant Stg as Staging
    participant Prod as Production
    Dev->>CI: Approved merge
    CI->>CI: Build and tests
    CI->>Stg: Deploy version
    Stg->>Stg: Smoke tests
    Stg-->>CI: Approval
    CI->>Prod: Authorized release
    Prod->>Prod: Health checks and monitoring
```

## 4. Smoke tests

Smoke tests are quick checks after deployment. Examples:

```bash
curl -i https://api.example.com/health
curl -i https://api.example.com/api/products
```

Use endpoints and data appropriate to your system. A protected endpoint may correctly return `401` without a token; that does not necessarily mean the deployment failed. Also validate an authenticated operation in a controlled environment.

## 5. Rollback

Rollback means returning to the previous version when the new release causes problems. A plan should define:

1. Who can authorize rollback.
2. Which stable artifact/image will be reused.
3. How traffic will be redirected or the version restored.
4. How database compatibility will be assessed.
5. How the incident will be communicated and recorded.

**Important:** reverting the application binary does not automatically undo database changes. Prefer backward-compatible migrations and expand-and-contract strategies. Restoring a backup must be planned because it may lose data written after that backup.

## 6. Operational security

- Least privilege for users, services, and pipelines.
- MFA and branch protection for release accounts.
- Secrets kept out of source code and rotated.
- Images and dependencies kept up to date.
- Audit trail for releases and configuration changes.
- Alerts for failures, latency, and downtime.
- Incident response procedure.

## 7. Exercise

Simulate a failed staging release. Write the procedure to stop promotion, identify the stable version, and recover service without deleting data.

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
