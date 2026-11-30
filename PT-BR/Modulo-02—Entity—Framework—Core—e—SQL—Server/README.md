

--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
## ☕ Apoie o meu trabalho

Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; 
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

Obrigado pelo seu apoio! ❤️

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------

# Módulo 02 — Entity Framework Core e SQL Server

## Objetivo
Conectar a `SalesManagement.Api` ao banco existente `SQLRoadmapTrainingDB`, compreender o Entity Framework Core e implementar operações de leitura e escrita usando a abordagem **Database First**.

> **Importante:** este módulo reutiliza o banco criado no SQL Developer Roadmap. Não crie outro banco, não execute migrations e não altere tabelas existentes durante as aulas. Primeiro vamos inspecionar o schema real.

## Aulas
1. [Preparação e validação do banco de dados](Aula-01-Preparacao-e-Validacao-do-Banco.md)
2. [Introdução ao Entity Framework Core](Aula-02-Introducao-ao-Entity-Framework-Core.md)
3. [Configuração da conexão com SQL Server](Aula-03-Conexao-com-SQL-Server.md)
4. [Database First — Scaffold do banco existente](Aula-04-Database-First-Scaffold.md)
5. [DbContext e entidades geradas](Aula-05-DbContext-e-Entidades.md)
6. [CRUD com Entity Framework Core](Aula-06-CRUD-com-EF-Core.md)
7. [Relacionamentos entre entidades](Aula-07-Relacionamentos-entre-Entidades.md)
8. [Consultas, filtros e paginação](Aula-08-Consultas-Filtros-e-Paginacao.md)

## Pré-requisitos
- SQL Server e SQL Server Management Studio (SSMS).
- Repositório do projeto ASP.NET Core Web API e solução `SalesManagement`.
- SDK do .NET 10 instalado (confirme com `dotnet --list-sdks`).
- Acesso ao banco `SQLRoadmapTrainingDB`.
- Conhecimentos básicos de C#, LINQ e HTTP.

## Estrutura sugerida
```text
aspnet-core-webapi-roadmap/
├── PT-BR/Modulo-02-Entity-Framework-Core/
├── EN/Module-02-Entity-Framework-Core/
└── src/SalesManagement.Api/
    ├── Data/
    ├── Models/Database/
    ├── Controllers/
    ├── DTOs/
    └── Program.cs
```

## Regra de segurança do módulo
- Não coloque senhas no GitHub.
- Use User Secrets em desenvolvimento.
- Não altere arquivos de entidades geradas manualmente sem entender o processo de scaffold.
- Não execute `database update`, `migrations add` ou comandos que alterem o schema neste módulo.
- A lista de tabelas do scaffold deve ser ajustada aos nomes reais encontrados no SSMS.

## Critério de conclusão
Ao final, a API deverá conectar-se ao banco existente, consultar dados de forma assíncrona, executar operações CRUD nas tabelas confirmadas e aplicar filtros/paginação. Só implementaremos entidades e relacionamentos que realmente existirem no banco.


--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
## ☕ Apoie o meu trabalho

Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; 
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

Obrigado pelo seu apoio! ❤️

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------


