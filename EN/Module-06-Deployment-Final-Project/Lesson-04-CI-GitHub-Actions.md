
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
# Lesson 04 — Continuous Integration with GitHub Actions

## 1. Goal

Continuous integration (CI) automates builds and tests whenever code changes. This reduces errors and provides feedback before release.

## 2. Basic workflow

Create `.github/workflows/ci.yml`. Adjust the SDK version and solution path:

```yaml
name: CI

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

permissions:
  contents: read

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x

      - name: Restore
        run: dotnet restore ./MySolution.sln

      - name: Build
        run: dotnet build ./MySolution.sln --configuration Release --no-restore

      - name: Test
        run: dotnet test ./MySolution.sln --configuration Release --no-build
```

Use reviewed Action versions and keep them updated. For higher security requirements, pin Actions to full commit SHAs and review permissions.

## 3. Publish an artifact

Add a `dotnet publish` step and upload the output as a workflow artifact. This lets you inspect or promote the same package between environments instead of rebuilding differently.

```yaml
      - name: Publish
        run: dotnet publish ./src/MyApi/MyApi.csproj -c Release -o ./publish

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: webapi-publish
          path: ./publish
```

## 4. GitHub secrets

Add credentials under Settings → Secrets and variables → Actions. Expose them only to the step that needs them:

```yaml
env:
  DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Do not print secrets. Use protected environments, required reviews, and least-privilege permissions. For cloud providers, prefer identity federation/OIDC when available instead of long-lived credentials.

## 5. CI is not CD

- **CI:** restores dependencies, builds, and tests.
- **CD:** delivers or deploys a version to an environment.

Start with CI. Automate production only after approvals, secrets, monitoring, and rollback are in place.

## 6. Exercise

1. Create the workflow.
2. Push a commit that passes build and tests.
3. Temporarily introduce a failing test and observe the pipeline.
4. Protect the main branch by requiring successful CI checks.

## References

- [GitHub Actions documentation](https://docs.github.com/actions)
- [Building and testing .NET](https://docs.github.com/actions/automating-builds-and-tests/building-and-testing-net)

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
