
--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
<p>## ☕ Apoie o meu trabalho</p>
<p>## ☕ Support my work</p>

<p>Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>
<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; &nbsp; &nbsp; &nbsp;
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------

# Módulo 03 — Clean Architecture
# Aula 03 — Estruturando a Solução

## Objetivo
Criar os projetos da arquitetura sem danificar a API existente.

## Antes de começar
Faça commit ou backup. Confirme o nome do arquivo `.sln` e o nome real do projeto Api. Os comandos abaixo pressupõem a pasta raiz da solução e um projeto chamado `SalesManagement.Api`.

## Criar projetos
```bash
dotnet new classlib -n SalesManagement.Domain -o src/SalesManagement.Domain
dotnet new classlib -n SalesManagement.Application -o src/SalesManagement.Application
dotnet new classlib -n SalesManagement.Infrastructure -o src/SalesManagement.Infrastructure
dotnet new xunit -n SalesManagement.UnitTests -o tests/SalesManagement.UnitTests
```

## Adicionar à solução
```bash
dotnet sln add src/SalesManagement.Domain/SalesManagement.Domain.csproj
dotnet sln add src/SalesManagement.Application/SalesManagement.Application.csproj
dotnet sln add src/SalesManagement.Infrastructure/SalesManagement.Infrastructure.csproj
dotnet sln add tests/SalesManagement.UnitTests/SalesManagement.UnitTests.csproj
```

## Configurar referências
```bash
dotnet add src/SalesManagement.Application reference src/SalesManagement.Domain
dotnet add src/SalesManagement.Infrastructure reference src/SalesManagement.Application
dotnet add src/SalesManagement.Infrastructure reference src/SalesManagement.Domain
dotnet add src/SalesManagement.Api reference src/SalesManagement.Application
dotnet add src/SalesManagement.Api reference src/SalesManagement.Infrastructure
dotnet add tests/SalesManagement.UnitTests reference src/SalesManagement.Domain
dotnet add tests/SalesManagement.UnitTests reference src/SalesManagement.Application
```
Se o projeto Api estiver em outro caminho, ajuste o comando. A Infrastructure pode precisar de pacotes EF Core compatíveis com a versão usada pela solução.

## Conferir
```bash
dotnet sln list
dotnet build
dotnet test
```

## Atenção com o projeto existente
Não mova `SalesDbContext`, entidades scaffolded ou migrations sem revisar namespaces, `DbSet`, configurações, connection string e referências. Uma organização comum é manter persistência em Infrastructure, mas faça a migração gradualmente. Preserve `SQLRoadmapTrainingDB`.

## Exercício
Crie os projetos, adicione as referências e faça um commit. Ainda não refatore todos os arquivos.

## Validação
`dotnet build` e `dotnet test` devem passar. Registre qualquer pacote ou referência que precisou ser ajustado.
 

--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
<p>## ☕ Apoie o meu trabalho</p>
<p>## ☕ Support my work</p>

<p>Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>
<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; &nbsp; &nbsp; &nbsp;
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------
