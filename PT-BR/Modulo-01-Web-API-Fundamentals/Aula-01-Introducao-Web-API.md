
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

# Módulo 01 — Fundamentos da Web API

# Aula 01 — Introdução à ASP.NET Core Web API

## 1. Objetivo da aula

Nesta aula, vamos conhecer os conceitos fundamentais de uma Web API e entender como a tecnologia ASP.NET Core permite desenvolver serviços modernos utilizando C# e .NET.

Ao longo deste roadmap, construiremos uma aplicação prática chamada **Sales Management API**, que permitirá gerenciar clientes, produtos e pedidos.

## 2. O que é uma API?

API significa **Application Programming Interface** (Interface de Programação de Aplicações).

Uma API é um conjunto de regras e mecanismos que permite que diferentes aplicações se comuniquem e compartilhem informações.

Por exemplo:

- Uma aplicação Angular pode consumir uma API desenvolvida em C#.
- Um aplicativo mobile pode consultar informações de clientes.
- Um sistema externo pode enviar pedidos para nossa aplicação.
- Uma aplicação pode consultar dados armazenados em um banco SQL Server.

### Exemplo prático

Imagine um sistema de vendas:

1. O usuário acessa uma aplicação web.
2. A aplicação solicita a lista de clientes.
3. A requisição é enviada para a Web API.
4. A API consulta o banco de dados.
5. A API retorna os dados em formato JSON.
6. A aplicação apresenta os clientes na tela.

## 3. O que é uma Web API?

Uma Web API é uma API disponibilizada através da web, normalmente utilizando o protocolo HTTP ou HTTPS.

Ela permite que diferentes aplicações se comuniquem independentemente da linguagem de programação ou plataforma utilizada.

Exemplo:

```http
GET https://localhost:7001/api/customers
```

Resposta:

```json
[
  {
    "id": 1,
    "fullName": "Joao Silva",
    "email": "joao@email.com"
  },
  {
    "id": 2,
    "fullName": "Maria Santos",
    "email": "maria@email.com"
  }
]
```

## 4. O que é ASP.NET Core Web API?

ASP.NET Core é um framework multiplataforma da Microsoft utilizado para desenvolver aplicações web e APIs utilizando C# e .NET.

Com ASP.NET Core Web API podemos:

- Criar serviços REST.
- Desenvolver endpoints HTTP.
- Integrar aplicações com bancos de dados.
- Implementar autenticação e autorização.
- Criar aplicações escaláveis.
- Integrar sistemas externos.
- Desenvolver arquiteturas baseadas em microsserviços.

## 5. Como funciona a comunicação entre aplicações?

A comunicação geralmente segue o modelo cliente-servidor.

**Cliente:** aplicação que solicita informações ou envia dados.

**Servidor:** aplicação que recebe as requisições, executa as regras de negócio e retorna respostas.

Exemplo de arquitetura:

```text
Angular / Mobile / External Application
                  |
                  | HTTP Request
                  v
          ASP.NET Core Web API
                  |
                  | Business Logic
                  v
             SQL Server
                  |
                  | Query Results
                  v
          ASP.NET Core Web API
                  |
                  | HTTP Response (JSON)
                  v
          Angular / Mobile
```

## 6. O que é REST?

REST significa **Representational State Transfer**.

É um estilo arquitetural utilizado para desenvolver serviços que se comunicam através de recursos identificados por URLs e métodos HTTP.

Uma API REST normalmente utiliza:

- Recursos identificados por URLs.
- Métodos HTTP.
- Representação de dados em JSON.
- Comunicação stateless.
- Códigos de status HTTP.

Exemplos de recursos da nossa aplicação:

```text
/api/customers
/api/products
/api/orders
```

## 7. Principais métodos HTTP

| Método | Finalidade | Exemplo |
|---|---|---|
| GET | Consultar dados | Buscar clientes |
| POST | Criar registros | Cadastrar cliente |
| PUT | Atualizar um registro | Atualizar cliente |
| PATCH | Atualizar parcialmente | Alterar e-mail |
| DELETE | Excluir registro | Excluir cliente |

Exemplos:

```http
GET /api/customers
GET /api/customers/1
POST /api/customers
PUT /api/customers/1
DELETE /api/customers/1
```

## 8. O que é JSON?

JSON significa **JavaScript Object Notation**.

É um formato leve de representação de dados, muito utilizado na comunicação entre aplicações.

Exemplo:

```json
{
  "id": 1,
  "fullName": "Joao Silva",
  "email": "joao@email.com",
  "isActive": true
}
```

A ASP.NET Core Web API possui suporte integrado para serialização e desserialização de JSON.

## 9. O que vamos desenvolver neste roadmap?

Nosso projeto prático será uma **Sales Management API**.

A aplicação terá os seguintes recursos:

### Customers
- Cadastrar clientes.
- Consultar clientes.
- Atualizar informações.
- Excluir clientes.

### Products
- Cadastrar produtos.
- Consultar produtos.
- Atualizar produtos.
- Controlar estoque.

### Orders
- Criar pedidos.
- Adicionar produtos aos pedidos.
- Calcular valores.
- Consultar histórico de vendas.

### Security
- Autenticação com JWT.
- Autorização baseada em usuários e permissões.

## 10. Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| C# | Linguagem de programação |
| .NET 10 | Plataforma de desenvolvimento |
| ASP.NET Core Web API | Desenvolvimento dos endpoints |
| Entity Framework Core | ORM e acesso a dados |
| SQL Server | Banco de dados |
| Swagger / OpenAPI | Documentação e testes da API |
| xUnit | Testes automatizados |
| Serilog | Logs e observabilidade |
| Docker | Containerização |
| GitHub Actions | CI/CD |

## 11. Exercícios práticos

Responda às seguintes perguntas:

1. O que significa API?
2. Qual é a diferença entre API e Web API?
3. O que é ASP.NET Core?
4. Qual é a função do protocolo HTTP?
5. Qual é a diferença entre GET e POST?
6. O que significa REST?
7. Por que JSON é utilizado na comunicação entre aplicações?
8. Como uma aplicação Angular pode consumir uma ASP.NET Core Web API?

## 12. Conclusão

Nesta aula, conhecemos os conceitos fundamentais de APIs, Web APIs, ASP.NET Core, REST, HTTP e JSON.

Esses conceitos serão utilizados durante todo o desenvolvimento do nosso projeto.

Na próxima aula, vamos preparar o ambiente de desenvolvimento e verificar os requisitos necessários para criar nossa primeira ASP.NET Core Web API.

---

**Projeto:** ASP.NET Core Web API Roadmap  
**Módulo:** 01 — Web API Fundamentals  
**Aula:** 01 — Introdução à ASP.NET Core Web API

**Autor:** Americanos Digital  
**GitHub:** https://github.com/americanosdigital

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
