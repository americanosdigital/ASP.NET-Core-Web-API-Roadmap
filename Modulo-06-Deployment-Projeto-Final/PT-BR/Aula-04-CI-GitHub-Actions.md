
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
# Aula 04 — Integração Contínua com GitHub Actions

## 1. Objetivo

Integração contínua (CI) automatiza build e testes sempre que o código muda. Isso reduz erros e fornece feedback antes da publicação.

## 2. Workflow básico

Crie `.github/workflows/ci.yml`. Ajuste a versão do SDK e o caminho da solução:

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

Use versões de Actions revisadas pela sua equipe e mantenha-as atualizadas. Em ambientes com exigência elevada de segurança, fixe Actions por SHA completo e revise permissões.

## 3. Publicação de artefato

É possível adicionar uma etapa de `dotnet publish` e fazer upload do resultado como artefato de workflow. Isso permite inspecionar ou promover o mesmo pacote entre ambientes, em vez de recompilar de forma diferente.

```yaml
      - name: Publish
        run: dotnet publish ./src/MyApi/MyApi.csproj -c Release -o ./publish

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: webapi-publish
          path: ./publish
```

## 4. Segredos no GitHub

Cadastre credenciais em Settings → Secrets and variables → Actions. Acesse-as somente na etapa que precisa delas:

```yaml
env:
  DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Não imprima segredos no console. Use ambientes protegidos, revisões obrigatórias e permissões mínimas. Para cloud providers, prefira federação de identidade/OIDC quando disponível, evitando credenciais permanentes.

## 5. CI não é CD

- **CI:** restaura dependências, compila e testa.
- **CD:** entrega ou publica uma versão em um ambiente.

Comece com CI. Só automatize produção depois de configurar aprovações, secrets, monitoramento e rollback.

## 6. Exercício

1. Crie o workflow.
2. Faça um commit que passe no build e nos testes.
3. Introduza temporariamente um teste que falhe e observe o pipeline.
4. Configure uma regra de proteção da branch principal para exigir CI aprovado.

## Referências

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
