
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
# Aula 08 — DTOs e Organização Inicial do Projeto

## 1. Objetivo
Entender o papel dos DTOs (Data Transfer Objects) e organizar a primeira versão do projeto para evitar expor diretamente os modelos internos da aplicação.

## 2. O que é um DTO?
DTO significa **Data Transfer Object**. É um objeto utilizado para transportar dados entre partes de um sistema ou entre a API e seus consumidores.

Por que usar DTOs?
- Controlar quais campos o cliente pode enviar.
- Controlar quais informações a API retorna.
- Evitar expor propriedades internas ou sensíveis.
- Evoluir contratos da API sem depender diretamente das entidades do banco.
- Aplicar validações específicas de entrada.

## 3. Estrutura inicial sugerida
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

Essa é uma organização inicial para fins didáticos. A arquitetura será refinada nos módulos seguintes.

## 4. Criar DTOs
Crie `DTOs/Customers/CreateCustomerDto.cs`:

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

Crie `DTOs/Customers/CustomerResponseDto.cs`:

```csharp
namespace SalesManagement.Api.DTOs.Customers;

public class CustomerResponseDto
{
    public int Id { get; set; }
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}
```

## 5. Usar DTOs no Controller
O exemplo abaixo utiliza uma lista em memória apenas para demonstrar o contrato. Na próxima etapa de persistência, substituiremos esse armazenamento por SQL Server e Entity Framework Core.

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
            nameof(GetAll),
            new { id = response.Id },
            response);
    }
}
```

> Observação: `CreatedAtAction` deve apontar para uma action de consulta por ID para gerar um cabeçalho Location útil. Para deixar o exemplo completo, adicione uma action `GetById` e use `nameof(GetById)`:

```csharp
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
```

Na action `Create`, substitua `nameof(GetAll)` por `nameof(GetById)`.

## 6. Validação automática
Com `[ApiController]`, erros de validação de Data Annotations normalmente geram uma resposta HTTP 400 automaticamente. Teste enviando um e-mail inválido ou omitindo `FullName`.

## 7. Exercícios
1. Crie os dois DTOs.
2. Atualize o controller para receber `CreateCustomerDto`.
3. Retorne `CustomerResponseDto` em vez do modelo interno.
4. Envie um e-mail inválido e observe a resposta.
5. Explique por que não devemos expor automaticamente nossas entidades de persistência.

## 8. Checklist de conclusão do Módulo 01
- [ ] Entendi os conceitos de API, Web API e REST.
- [ ] Preparei o ambiente .NET.
- [ ] Criei e executei uma Web API.
- [ ] Conheço Controllers e Endpoints.
- [ ] Pratiquei os métodos HTTP e CRUD.
- [ ] Conheço os principais HTTP Status Codes.
- [ ] Configurei ou explorei OpenAPI/Swagger.
- [ ] Criei DTOs e organizei os arquivos iniciais.

## 9. Próximo módulo
No **Módulo 02 — Entity Framework Core e SQL Server**, vamos conectar a API ao banco `SQLRoadmapTrainingDB`, validar seu esquema e mapear as tabelas existentes utilizando a abordagem Database First.

Não criaremos outro banco de dados nem alteraremos o esquema existente sem antes analisar sua estrutura.

---
**Projeto:** ASP.NET Core Web API Roadmap  
**Módulo:** 01 — Fundamentos da Web API  
**Aula:** 08 — DTOs e Organização Inicial do Projeto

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

