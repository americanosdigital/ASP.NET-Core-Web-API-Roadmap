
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


# ASP.NET-Core-Web-API-Roadmap PTBR

![.NET](https://img.shields.io/badge/.NET-10.0-purple)
![C#](https://img.shields.io/badge/C%23-14.0-blue)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-blueviolet)
![Entity Framework Core](https://img.shields.io/badge/Entity%20Framework%20Core-ORM-green)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-red)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

## 📌 Sobre o Projeto

O **ASP.NET Core Web API Roadmap** é um projeto de aprendizado prático e desenvolvimento profissional, criado para estudar e demonstrar conhecimentos no desenvolvimento de APIs RESTful utilizando o ecossistema .NET.

O roadmap está organizado em seis módulos, com conteúdo teórico, exemplos de código, exercícios práticos e um projeto final.

A documentação será disponibilizada em português (PT-BR) e inglês (EN).

Este projeto também dará continuidade ao conhecimento desenvolvido no meu repositório SQL Developer Roadmap, reutilizando o banco de dados `SQLRoadmapTrainingDB`.

## 🎯 Objetivos

- Desenvolver APIs RESTful com ASP.NET Core.
- Aplicar C# e programação orientada a objetos.
- Utilizar Entity Framework Core para acesso a dados.
- Integrar aplicações .NET com SQL Server.
- Aplicar princípios SOLID e Clean Architecture.
- Implementar autenticação e autorização com JWT.
- Desenvolver testes unitários e de integração.
- Implementar logging, validações e tratamento de exceções.
- Trabalhar com Docker e CI/CD.
- Construir uma aplicação prática para demonstrar conhecimentos técnicos.

## 🛠️ Tecnologias e Ferramentas

| Tecnologia | Finalidade |
|---|---|
| C# 14 | Linguagem de programação |
| .NET 10 | Plataforma de desenvolvimento |
| ASP.NET Core Web API | Desenvolvimento de APIs REST |
| Entity Framework Core | ORM e acesso a dados |
| SQL Server | Banco de dados relacional |
| LINQ | Consultas e manipulação de dados |
| Swagger / OpenAPI | Documentação de APIs |
| JWT | Autenticação e autorização |
| xUnit | Testes automatizados |
| Serilog | Logging |
| Docker | Containerização |
| Git / GitHub | Controle de versão |
| GitHub Actions | Automação e CI/CD |

## 📚 Estrutura do Roadmap

### Módulo 01 — Fundamentos de Web API

- HTTP, REST e JSON.
- Métodos HTTP e códigos de status.
- Criação de projetos ASP.NET Core Web API.
- Controllers e endpoints.
- Routing e parâmetros.
- Injeção de dependência (DI).
- Swagger e OpenAPI.
- Configurações da aplicação.

### Módulo 02 — Entity Framework Core e SQL Server

- Introdução ao Entity Framework Core.
- Integração com SQL Server.
- DbContext e DbSet.
- Mapeamento de banco de dados existente (Database First).
- Entidades e relacionamentos.
- Primary Keys e Foreign Keys.
- Fluent API.
- Consultas LINQ.
- Operações assíncronas.
- Paginação e filtros.

### Módulo 03 — Arquitetura e Boas Práticas

- Clean Architecture.
- Princípios SOLID.
- Repository Pattern.
- DTOs e mapeamento de objetos.
- FluentValidation.
- Tratamento global de exceções.
- Separação de responsabilidades.
- Organização de projetos e camadas.

### Módulo 04 — Segurança e Autenticação

- Autenticação e autorização.
- JWT Bearer Authentication.
- Roles e Claims.
- Hash de senhas.
- Refresh Tokens.
- CORS.
- Proteção de endpoints.
- Boas práticas de segurança.

### Módulo 05 — Desenvolvimento Avançado de APIs

- Testes unitários com xUnit.
- Testes de integração.
- Logging com Serilog.
- Middlewares personalizados.
- Cache.
- Versionamento de APIs.
- Health Checks.
- Performance e otimização.

### Módulo 06 — Projeto Final e Deploy

- Docker e Docker Compose.
- GitHub Actions.
- CI/CD.
- Configuração de ambientes.
- Publicação de APIs.
- Documentação técnica.
- Projeto final: Sales Management API.

## 🗄️ Banco de Dados — SQLRoadmapTrainingDB

Este projeto reutilizará o banco de dados desenvolvido no meu repositório SQL Developer Roadmap.

**Database:** `SQLRoadmapTrainingDB`

**Principais tabelas previstas:**

- `Customers`
- `Products`
- `Orders`
- `OrderItems`

A integração será realizada utilizando Entity Framework Core, inicialmente com a abordagem **Database First**.

Antes de implementar a conexão, serão realizadas as seguintes verificações:

1. Identificação das tabelas existentes.
2. Verificação das colunas e tipos de dados.
3. Identificação das Primary Keys.
4. Identificação das Foreign Keys.
5. Validação dos relacionamentos.

O objetivo é preservar a estrutura existente do banco de dados, evitando recriar ou modificar tabelas inadvertidamente.

Repositório relacionado: [SQL Developer Roadmap](https://github.com/americanosdigital)

## 🚀 Projeto Final — Sales Management API

Ao longo do roadmap, será desenvolvida uma API de gerenciamento de vendas utilizando ASP.NET Core Web API, Entity Framework Core e SQL Server.

**Funcionalidades planejadas:**

- Gerenciamento de clientes (Customers).
- Gerenciamento de produtos (Products).
- Controle de estoque.
- Gerenciamento de pedidos (Orders).
- Gerenciamento de itens dos pedidos (OrderItems).
- Autenticação e autorização.
- Consultas e relatórios de vendas.
- Validação de dados.
- Testes automatizados.
- Documentação com Swagger.

## 📂 Estrutura do Repositório

```text
aspnet-core-webapi-roadmap/
│
├── README.md
├── README-EN.md
│
├── PT-BR/
│   ├── Modulo-01-Web-API-Fundamentals/
│   ├── Modulo-02-Entity-Framework-Core/
│   ├── Modulo-03-Clean-Architecture/
│   ├── Modulo-04-Authentication-Security/
│   ├── Modulo-05-Advanced-API-Development/
│   └── Modulo-06-Deployment-Final-Project/
│
├── EN/
│   ├── Module-01-Web-API-Fundamentals/
│   ├── Module-02-Entity-Framework-Core/
│   ├── Module-03-Clean-Architecture/
│   ├── Module-04-Authentication-Security/
│   ├── Module-05-Advanced-API-Development/
│   └── Module-06-Deployment-Final-Project/
│
└── src/
    └── SalesManagement.Api/
```

## 💻 Requisitos

- .NET 10 SDK.
- Visual Studio compatível com .NET 10.
- SQL Server.
- SQL Server Management Studio (SSMS).
- Git.
- Conta no GitHub.

## 📈 Progresso do Roadmap

- [ ] Módulo 01 — Fundamentos de Web API.
- [ ] Módulo 02 — Entity Framework Core.
- [ ] Módulo 03 — Clean Architecture.
- [ ] Módulo 04 — Segurança e Autenticação.
- [ ] Módulo 05 — Desenvolvimento Avançado.
- [ ] Módulo 06 — Projeto Final e Deploy.

## 👨‍💻 Autor

**Americano Digital**

Full Stack .NET Developer | C# | ASP.NET Core | Angular | SQL Server

- GitHub: [americanosdigital](https://github.com/americanosdigital)
- LinkedIn: [Wellington Americano](https://www.linkedin.com/in/wellington-de-oliveira-8100b139/)


Cada contribuição é muito bem-vinda e ajuda a manter meus projetos e estudos em andamento.

Muito obrigado pelo apoio! ❤️

---

**Learning by building. Building to grow!**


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
