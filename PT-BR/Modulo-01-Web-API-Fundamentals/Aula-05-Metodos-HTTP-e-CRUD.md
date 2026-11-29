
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
# Aula 05 — Métodos HTTP e Operações CRUD

## 1. Objetivo
Entender como os métodos HTTP representam operações de criação, leitura, atualização e exclusão (CRUD).

## 2. Métodos HTTP
| Método | Uso comum | Exemplo |
|---|---|---|
| GET | Consultar recurso | `GET /api/customers` |
| POST | Criar recurso | `POST /api/customers` |
| PUT | Substituir/atualizar recurso | `PUT /api/customers/1` |
| PATCH | Atualizar parcialmente | `PATCH /api/customers/1` |
| DELETE | Remover recurso | `DELETE /api/customers/1` |

## 3. Exemplo didático em memória
O exemplo abaixo demonstra os verbos HTTP sem banco de dados. Os dados são temporários e serão perdidos quando a aplicação reiniciar. Não é uma solução de persistência para produção.

Crie `Models/Customer.cs`:

```csharp
namespace SalesManagement.Api.Models;

public class Customer
{
    public int Id { get; set; }
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}
```

Crie `Controllers/CustomersController.cs`:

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
        new Customer { Id = 1, FullName = "Joao Silva", Email = "joao@example.com" },
        new Customer { Id = 2, FullName = "Maria Santos", Email = "maria@example.com" }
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

> Esse exemplo é intencionalmente simples para demonstrar HTTP. Em aulas futuras, vamos separar DTOs, validação, serviços e persistência no SQL Server. Uma lista estática também não é segura para uso concorrente nem apropriada como armazenamento real.

## 4. Testar as operações
Use Swagger UI, uma extensão REST Client ou outra ferramenta HTTP.

**Consultar todos:**
```http
GET /api/customers
```

**Consultar um:**
```http
GET /api/customers/1
```

**Criar:**
```http
POST /api/customers
Content-Type: application/json

{
  "fullName": "Ana Costa",
  "email": "ana@example.com"
}
```

**Atualizar:**
```http
PUT /api/customers/1
Content-Type: application/json

{
  "id": 1,
  "fullName": "Joao Silva Atualizado",
  "email": "joao.updated@example.com"
}
```

**Excluir:**
```http
DELETE /api/customers/1
```

## 5. Exercícios
- Teste um ID que não existe.
- Crie dois clientes.
- Atualize um cliente.
- Exclua um cliente.
- Reinicie a aplicação e observe o que acontece com os dados.

## 6. Checklist
- [ ] Entendi GET, POST, PUT, PATCH e DELETE.
- [ ] Implementei operações CRUD introdutórias.
- [ ] Testei respostas de sucesso e recurso inexistente.
- [ ] Entendi a limitação do armazenamento em memória.

## 7. Próxima aula
Na Aula 06, vamos estudar os códigos de status HTTP e o tratamento de erros.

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
