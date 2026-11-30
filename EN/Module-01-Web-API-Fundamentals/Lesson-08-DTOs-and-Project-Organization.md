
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

# Module 01 — Web API Fundamentals
# Lesson 08 — DTOs and Initial Project Organization

## 1. Objective
Understand the role of DTOs (Data Transfer Objects) and organize the first version of the project to avoid exposing internal application models directly.

## 2. What is a DTO?
DTO stands for **Data Transfer Object**. It is an object used to transfer data between parts of a system or between an API and its consumers.

Why use DTOs?
- Control which fields clients can send.
- Control which information the API returns.
- Avoid exposing internal or sensitive properties.
- Evolve API contracts independently from database entities.
- Apply input-specific validation.

## 3. Suggested initial structure
```text
SalesManagement/
├── SalesManagement.sln
└── SalesManagement.Api/
    ├── Controllers/
    ├── DTOs/
    │   └── Customers/
    ├── Models/
    ├── Program.cs
    └── appsettings.json
```

This is an initial teaching structure. We will refine the architecture in later modules.

## 4. Create DTOs
Create `DTOs/Customers/CreateCustomerDto.cs`:

```csharp
using System.ComponentModel.DataAnnotations;

namespace SalesManagement.Api.DTOs.Customers;

public class CreateCustomerDto
{
    [Required]
    [StringLength(100, MinimumLength = 2)]
    public string FullName { get; set; } = string.Empty;

    [Required]
    [EmailAddress]
    [StringLength(150)]
    public string Email { get; set; } = string.Empty;
}
```

Create `DTOs/Customers/CustomerResponseDto.cs`:

```csharp
namespace SalesManagement.Api.DTOs.Customers;

public class CustomerResponseDto
{
    public int Id { get; set; }
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}
```

## 5. Use DTOs in a Controller
The following example uses an in-memory list only to demonstrate the contract. In the persistence module, we will replace it with SQL Server and Entity Framework Core.

```csharp
using Microsoft.AspNetCore.Mvc;
using SalesManagement.Api.DTOs.Customers;
using SalesManagement.Api.Models;

namespace SalesManagement.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class CustomersController : ControllerBase
{
    private static readonly List<Customer> Customers = [];

    [HttpGet]
    public ActionResult<IEnumerable<CustomerResponseDto>> GetAll()
    {
        var response = Customers.Select(customer => new CustomerResponseDto
        {
            Id = customer.Id,
            FullName = customer.FullName,
            Email = customer.Email
        });

        return Ok(response);
    }

    [HttpGet("{id:int}")]
    public ActionResult<CustomerResponseDto> GetById(int id)
    {
        var customer = Customers.FirstOrDefault(c => c.Id == id);
        if (customer is null)
            return NotFound();

        return Ok(new CustomerResponseDto
        {
            Id = customer.Id,
            FullName = customer.FullName,
            Email = customer.Email
        });
    }

    [HttpPost]
    public ActionResult<CustomerResponseDto> Create(CreateCustomerDto input)
    {
        var customer = new Customer
        {
            Id = Customers.Count == 0 ? 1 : Customers.Max(c => c.Id) + 1,
            FullName = input.FullName,
            Email = input.Email
        };

        Customers.Add(customer);

        var response = new CustomerResponseDto
        {
            Id = customer.Id,
            FullName = customer.FullName,
            Email = customer.Email
        };

        return CreatedAtAction(
            nameof(GetById),
            new { id = response.Id },
            response);
    }
}
```

> Note: `CreatedAtAction` points to the `GetById` action so that the response can include a useful Location header.

## 6. Automatic validation
With `[ApiController]`, Data Annotations validation errors normally produce an automatic HTTP 400 response. Test this by sending an invalid email address or omitting `FullName`.

## 7. Exercises
1. Create both DTOs.
2. Update the controller to accept `CreateCustomerDto`.
3. Return `CustomerResponseDto` instead of the internal model.
4. Send an invalid email and inspect the response.
5. Explain why persistence entities should not automatically be exposed.

## 8. Module 01 completion checklist
- [ ] I understand API, Web API, and REST concepts.
- [ ] I prepared the .NET environment.
- [ ] I created and ran a Web API.
- [ ] I understand Controllers and Endpoints.
- [ ] I practiced HTTP methods and CRUD.
- [ ] I know the main HTTP status codes.
- [ ] I configured or explored OpenAPI/Swagger.
- [ ] I created DTOs and organized the initial files.

## 9. Next module
In **Module 02 — Entity Framework Core and SQL Server**, we will connect the API to the existing `SQLRoadmapTrainingDB` database, validate its schema, and map existing tables using the Database First approach.

We will not create another database or change the existing schema before reviewing its structure.

---
**Project:** ASP.NET Core Web API Roadmap  
**Module:** 01 — Web API Fundamentals  
**Lesson:** 08 — DTOs and Initial Project Organization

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

