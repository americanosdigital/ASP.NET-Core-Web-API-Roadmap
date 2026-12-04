 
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
&nbsp; 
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

## Objetivo
Organizar a API SalesManagement em camadas com responsabilidades claras, dependências controladas e testes unitários. Ao final, você deverá conseguir explicar a regra de dependência, separar regras de negócio da infraestrutura e testar casos de uso sem depender do SQL Server.

## Pré-requisitos
- Módulo 01 — Fundamentos da Web API.
- Módulo 02 — Entity Framework Core e SQL Server.
- Solução compilando e conexão com `SQLRoadmapTrainingDB` validada.

> **Importante:** este módulo reutiliza o banco `SQLRoadmapTrainingDB`. Não crie outro banco nem altere tabelas existentes sem conferir o esquema. Os exemplos de Customer são ilustrativos: adapte nomes, propriedades e namespaces ao projeto real.

## Estrutura de referência
```text
SalesManagement/
├── src/
│   ├── SalesManagement.Api/
│   ├── SalesManagement.Application/
│   ├── SalesManagement.Domain/
│   └── SalesManagement.Infrastructure/
└── tests/
    └── SalesManagement.UnitTests/
```

## Regra de dependência
- **Domain:** entidades, objetos de valor e regras centrais. Não depende de EF Core, SQL Server, ASP.NET Core ou Infrastructure.
- **Application:** casos de uso, contratos e orquestração. Depende de Domain.
- **Infrastructure:** persistência e integrações externas. Implementa contratos das camadas internas.
- **Api:** entrada HTTP e composição da aplicação. Configura DI e traduz resultados para respostas HTTP.

As dependências apontam para dentro: `Infrastructure -> Application/Domain`, `Application -> Domain`. Domain permanece independente.

## Aulas
1. Introdução à Clean Architecture
2. Camadas e separação de responsabilidades
3. Estruturando a solução
4. Dependency Injection e inversão de dependência
5. Repository Pattern e Unit of Work
6. Services e casos de uso
7. Validação, erros e Result Pattern
8. Testes unitários com xUnit e Moq

## Como estudar
Siga as aulas na ordem. Faça commits pequenos, compile e execute os testes após cada mudança. Não mova classes geradas pelo EF Core automaticamente: confira dependências, namespaces e configuração antes de reorganizar.

## Critérios de conclusão
- [ ] Projetos e referências criados sem dependências indevidas.
- [ ] Regras de negócio fora dos controllers.
- [ ] Interfaces de aplicação implementadas pela infraestrutura.
- [ ] DI configurada em um ponto claro de composição.
- [ ] Erros mapeados para respostas HTTP adequadas.
- [ ] Testes unitários executados com sucesso.
- [ ] `dotnet build` e `dotnet test` concluídos.

  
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
&nbsp; 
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
