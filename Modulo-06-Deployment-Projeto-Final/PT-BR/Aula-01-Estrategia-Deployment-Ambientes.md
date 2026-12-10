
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
# Aula 01 — Estratégia de Deployment e Ambientes

## 1. Objetivo

Deployment é o processo de disponibilizar uma versão da aplicação em um ambiente onde ela possa ser utilizada. Não é apenas copiar arquivos: envolve build, testes, configuração, banco de dados, segurança, monitoramento e possibilidade de recuperação.

## 2. Ambientes

Uma separação comum é:

| Ambiente | Finalidade | Dados |
|---|---|---|
| Development | Desenvolvimento local | Dados fictícios |
| Test | Testes automatizados e integração | Dados isolados |
| Staging | Validação próxima da produção | Dados mascarados ou sintéticos |
| Production | Uso real | Dados reais protegidos |

Cada ambiente deve ter configurações próprias. Não use dados pessoais reais em ambientes de teste sem base legal, proteção e autorização apropriadas.

## 3. Fluxo de entrega

```mermaid
flowchart TD
    A[Alteração no código] --> B[Pull Request]
    B --> C[Build]
    C --> D[Testes automatizados]
    D --> E{Tudo aprovado?}
    E -- Não --> F[Corrigir]
    F --> B
    E -- Sim --> G[Gerar artefato ou imagem]
    G --> H[Homologação]
    H --> I[Validação]
    I --> J[Produção]
    J --> K[Monitoramento]
```

## 4. Build e publicação

Build transforma o código-fonte em artefatos executáveis. Publicação prepara esses artefatos para execução:

```bash
dotnet restore
dotnet build --configuration Release --no-restore
dotnet test --configuration Release --no-build
dotnet publish --configuration Release --output ./publish
```

Execute os comandos na pasta da solução ou ajuste os caminhos para o projeto correto. Em repositórios com múltiplos projetos, informe explicitamente o `.sln` ou `.csproj`.

## 5. Estratégias de deployment

- **Recreate:** interrompe a versão atual e inicia a nova. Simples, mas pode gerar indisponibilidade.
- **Rolling:** substitui instâncias gradualmente.
- **Blue-green:** mantém dois ambientes e alterna o tráfego após validação.
- **Canary:** libera a versão nova para uma pequena parcela do tráfego e amplia gradualmente.

A estratégia depende da infraestrutura, do orçamento e da tolerância à indisponibilidade.

## 6. Banco de dados e migrations

Alterações de banco precisam ser planejadas junto com a aplicação. Em produção, evite aplicar migrations automaticamente no startup sem avaliar concorrência, permissões, impacto e plano de rollback.

Uma abordagem controlada é gerar um script SQL revisável:

```bash
dotnet ef migrations script --idempotent --output migration.sql
```

Revise o script, faça backup quando apropriado e aplique-o por um processo autorizado. Para mudanças incompatíveis, considere a técnica expand-and-contract: primeiro adicione estruturas compatíveis, migre o uso e só depois remova estruturas antigas.

## 7. Exercício

1. Desenhe o fluxo de entrega do seu projeto.
2. Identifique quais configurações mudam entre Development, Staging e Production.
3. Descreva como faria backup e recuperação do banco.
4. Escolha uma estratégia de deployment e justifique.

## Referências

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
