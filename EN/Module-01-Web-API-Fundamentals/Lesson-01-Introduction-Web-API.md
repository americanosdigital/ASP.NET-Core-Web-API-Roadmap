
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



# Module 01 — Web API Fundamentals

# Lesson 01 — Introduction to ASP.NET Core Web API

## 1. Lesson Objective

In this lesson, we will learn the fundamental concepts of Web APIs and understand how ASP.NET Core allows developers to build modern services using C# and .NET.

Throughout this roadmap, we will build a practical application called **Sales Management API**, which will manage customers, products, and orders.

## 2. What Is an API?

API stands for **Application Programming Interface**.

An API is a set of rules and mechanisms that allows different applications to communicate and exchange information.

For example:

- An Angular application can consume an API developed in C#.
- A mobile application can retrieve customer information.
- An external system can send orders to our application.
- An application can retrieve data stored in a SQL Server database.

### Practical Example

Imagine a sales management system:

1. A user accesses a web application.
2. The application requests the customer list.
3. The request is sent to the Web API.
4. The API queries the database.
5. The API returns the data in JSON format.
6. The application displays the customers.

## 3. What Is a Web API?

A Web API is an API exposed through the web, usually using the HTTP or HTTPS protocol.

It allows different applications to communicate regardless of their programming language or platform.

Example:

```http
GET https://localhost:7001/api/customers
```

Response:

```json
[
  {
    "id": 1,
    "fullName": "John Smith",
    "email": "john@email.com"
  },
  {
    "id": 2,
    "fullName": "Mary Santos",
    "email": "mary@email.com"
  }
]
```

## 4. What Is ASP.NET Core Web API?

ASP.NET Core is Microsoft's cross-platform framework for building web applications and APIs using C# and .NET.

With ASP.NET Core Web API, we can:

- Create REST services.
- Develop HTTP endpoints.
- Integrate applications with databases.
- Implement authentication and authorization.
- Build scalable applications.
- Integrate external systems.
- Develop microservices-based architectures.

## 5. How Does Application Communication Work?

Communication generally follows the client-server model.

**Client:** an application that requests information or sends data.

**Server:** an application that receives requests, executes business rules, and returns responses.

Example architecture:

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

## 6. What Is REST?

REST stands for **Representational State Transfer**.

It is an architectural style used to build services that communicate through resources identified by URLs and HTTP methods.

A REST API typically uses:

- Resources identified by URLs.
- HTTP methods.
- JSON data representation.
- Stateless communication.
- HTTP status codes.

Examples of resources in our application:

```text
/api/customers
/api/products
/api/orders
```

## 7. Main HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get customers |
| POST | Create records | Create a customer |
| PUT | Update a resource | Update a customer |
| PATCH | Partially update | Change an email |
| DELETE | Delete a resource | Delete a customer |

Examples:

```http
GET /api/customers
GET /api/customers/1
POST /api/customers
PUT /api/customers/1
DELETE /api/customers/1
```

## 8. What Is JSON?

JSON stands for **JavaScript Object Notation**.

It is a lightweight data representation format widely used for communication between applications.

Example:

```json
{
  "id": 1,
  "fullName": "John Smith",
  "email": "john@email.com",
  "isActive": true
}
```

ASP.NET Core Web API provides built-in support for JSON serialization and deserialization.

## 9. What Will We Build in This Roadmap?

Our practical project will be a **Sales Management API**.

The application will include the following resources:

### Customers
- Create customers.
- Retrieve customers.
- Update customer information.
- Delete customers.

### Products
- Create products.
- Retrieve products.
- Update products.
- Manage inventory.

### Orders
- Create orders.
- Add products to orders.
- Calculate order totals.
- Retrieve sales history.

### Security
- JWT authentication.
- User and permission-based authorization.

## 10. Technologies Used

| Technology | Purpose |
|---|---|
| C# | Programming language |
| .NET 10 | Development platform |
| ASP.NET Core Web API | API development |
| Entity Framework Core | ORM and data access |
| SQL Server | Database |
| Swagger / OpenAPI | API documentation and testing |
| xUnit | Automated testing |
| Serilog | Logging and observability |
| Docker | Containerization |
| GitHub Actions | CI/CD |

## 11. Practical Exercises

Answer the following questions:

1. What does API stand for?
2. What is the difference between an API and a Web API?
3. What is ASP.NET Core?
4. What is the purpose of the HTTP protocol?
5. What is the difference between GET and POST?
6. What does REST stand for?
7. Why is JSON used for communication between applications?
8. How can an Angular application consume an ASP.NET Core Web API?

## 12. Conclusion

In this lesson, we learned the fundamental concepts of APIs, Web APIs, ASP.NET Core, REST, HTTP, and JSON.

These concepts will be used throughout the development of our project.

In the next lesson, we will prepare the development environment and check the requirements for creating our first ASP.NET Core Web API.

---

**Project:** ASP.NET Core Web API Roadmap  
**Module:** 01 — Web API Fundamentals  
**Lesson:** 01 — Introduction to ASP.NET Core Web API

**Author:** Americanos Digital  
**GitHub:** https://github.com/americanosdigital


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
