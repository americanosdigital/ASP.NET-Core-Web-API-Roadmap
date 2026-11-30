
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
# Lesson 05 — HTTP Methods and CRUD Operations

## 1. Objective
Understand how HTTP methods represent create, read, update, and delete (CRUD) operations.

## 2. HTTP methods
| Method | Common use | Example |
|---|---|---|
| GET | Retrieve a resource | `GET /api/customers` |
| POST | Create a resource | `POST /api/customers` |
| PUT | Replace/update a resource | `PUT /api/customers/1` |
| PATCH | Partially update a resource | `PATCH /api/customers/1` |
| DELETE | Remove a resource | `DELETE /api/customers/1` |

## 3. In-memory teaching example
The following example demonstrates HTTP verbs without a database. Data is temporary and is lost when the application restarts. This is not production persistence.

Create `Models/Customer.cs`:

```csharp
namespace SalesManagement.Api.Models;

public class Customer
{
    public int Id { get; set; }
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}
```

Create `Controllers/CustomersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using SalesManagement.Api.Models;

namespace SalesManagement.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class CustomersController : ControllerBase
{
    private static readonly List<Customer> Customers =
    [
        new Customer { Id = 1, FullName = "John Smith", Email = "john@example.com" },
        new Customer { Id = 2, FullName = "Mary Santos", Email = "mary@example.com" }
    ];

    [HttpGet]
    public ActionResult<IEnumerable<Customer>> GetAll()
        => Ok(Customers);

    [HttpGet("{id:int}")]
    public ActionResult<Customer> GetById(int id)
    {
        var customer = Customers.FirstOrDefault(c => c.Id == id);
        return customer is null ? NotFound() : Ok(customer);
    }

    [HttpPost]
    public ActionResult<Customer> Create(Customer customer)
    {
        customer.Id = Customers.Count == 0 ? 1 : Customers.Max(c => c.Id) + 1;
        Customers.Add(customer);

        return CreatedAtAction(
            nameof(GetById),
            new { id = customer.Id },
            customer);
    }

    [HttpPut("{id:int}")]
    public IActionResult Update(int id, Customer input)
    {
        var customer = Customers.FirstOrDefault(c => c.Id == id);
        if (customer is null)
            return NotFound();

        customer.FullName = input.FullName;
        customer.Email = input.Email;

        return NoContent();
    }

    [HttpDelete("{id:int}")]
    public IActionResult Delete(int id)
    {
        var customer = Customers.FirstOrDefault(c => c.Id == id);
        if (customer is null)
            return NotFound();

        Customers.Remove(customer);
        return NoContent();
    }
}
```

> This intentionally simple example demonstrates HTTP. Later lessons will separate DTOs, validation, services, and SQL Server persistence. A static list is not safe for concurrent production use and is not real storage.

## 4. Test the operations
Use Swagger UI, a REST Client extension, or another HTTP tool.

**Retrieve all:**
```http
GET /api/customers
```

**Retrieve one:**
```http
GET /api/customers/1
```

**Create:**
```http
POST /api/customers
Content-Type: application/json

{
  "fullName": "Ana Costa",
  "email": "ana@example.com"
}
```

**Update:**
```http
PUT /api/customers/1
Content-Type: application/json

{
  "id": 1,
  "fullName": "John Smith Updated",
  "email": "john.updated@example.com"
}
```

**Delete:**
```http
DELETE /api/customers/1
```

## 5. Exercises
- Request an ID that does not exist.
- Create two customers.
- Update a customer.
- Delete a customer.
- Restart the application and observe what happens to the data.

## 6. Checklist
- [ ] I understand GET, POST, PUT, PATCH, and DELETE.
- [ ] I implemented introductory CRUD operations.
- [ ] I tested success and not-found responses.
- [ ] I understand the limitations of in-memory storage.

## 7. Next lesson
In Lesson 06, we will study HTTP status codes and error handling.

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

