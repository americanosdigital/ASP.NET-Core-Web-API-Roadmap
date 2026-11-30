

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
# Aula 02 — Introdução ao Entity Framework Core

## Objetivo
Entender o EF Core, ORM, entidades, `DbContext`, LINQ e a diferença entre Database First e Code First.

## 1. O que é um ORM?
ORM significa *Object-Relational Mapper*. Ele mapeia objetos C# para tabelas relacionais e permite consultar e persistir dados usando código .NET.

O **Entity Framework Core (EF Core)** é o ORM da Microsoft para aplicações .NET.

## 2. Conceitos principais
- **Entidade:** classe C# que representa uma tabela ou objeto persistido.
- **Propriedade:** representa um campo/coluna.
- **DbContext:** unidade de trabalho que gerencia a conexão e o acesso às entidades.
- **DbSet<TEntity>:** representa o conjunto de entidades de um tipo.
- **LINQ:** permite escrever consultas tipadas em C#.
- **Change Tracking:** acompanha alterações nas entidades para persistência.

Exemplo conceitual:
```csharp
public class Customer
{
    public int CustomerId { get; set; }
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}
```

A classe acima é apenas ilustrativa. No nosso projeto, a definição oficial será gerada a partir do schema real do SQL Server.

## 3. Database First x Code First
| Abordagem | Fluxo |
|---|---|
| Database First | O banco existente é a fonte; o EF Core gera classes e mapeamentos. |
| Code First | As classes/configurações são a fonte; migrations atualizam o banco. |

Neste roadmap usaremos **Database First**, pois já existe o banco `SQLRoadmapTrainingDB`.

## 4. Consulta LINQ conceitual
```csharp
var activeCustomers = await context.Customers
    .Where(customer => customer.IsActive)
    .OrderBy(customer => customer.FullName)
    .ToListAsync();
```

Este exemplo depende de a tabela e as propriedades indicadas existirem com esses nomes. Confirme no scaffold antes de utilizá-lo.

## 5. SQL gerado
O EF Core traduz expressões LINQ compatíveis para SQL. Para verificar o SQL de uma consulta:

```csharp
var query = context.Customers
    .Where(customer => customer.IsActive);

Console.WriteLine(query.ToQueryString());
```

`ToQueryString()` é útil durante desenvolvimento e diagnóstico. Evite expor informações sensíveis nos logs.

## Exercício
1. Explique com suas palavras o que é um ORM.
2. Diferencie `DbContext` e `DbSet`.
3. Explique por que Database First é adequado ao nosso banco já existente.
4. Identifique no código de exemplo quais partes representam filtro e ordenação.

## Critério de conclusão
Você deve compreender como o EF Core mapeia tabelas para entidades e por que vamos gerar o modelo a partir do banco real.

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

