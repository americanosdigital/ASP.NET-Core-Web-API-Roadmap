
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
# Aula 07 — Relacionamentos entre entidades

## Objetivo
Entender como o EF Core representa relacionamentos que já existem no schema SQL Server.

## 1. Tipos comuns
- Um-para-muitos (1:N): um cliente pode possuir vários pedidos.
- Muitos-para-muitos (N:N): vários registros de um lado se relacionam a vários do outro, normalmente por uma tabela de junção.
- Um-para-um (1:1): uma entidade está associada a no máximo uma entidade do outro lado.

Esses exemplos são conceitos. Só implemente relações que tenham sido confirmadas pelas foreign keys do banco.

## 2. Propriedades de navegação
O scaffold pode gerar:
- propriedade FK, como `CustomerId`;
- navegação de referência, como `Customer`;
- coleção de navegação, como `Orders`.

Os nomes exatos dependem do schema e do scaffold.

## 3. Carregamento de dados relacionados
### Eager loading
```csharp
var orders = await dbContext.Orders
    .Include(order => order.Customer)
    .AsNoTracking()
    .ToListAsync();
```

### Projeção com Select
```csharp
var result = await dbContext.Orders
    .AsNoTracking()
    .Select(order => new
    {
        order.OrderId,
        CustomerName = order.Customer.FullName
    })
    .ToListAsync();
```

Use apenas se `Orders`, `OrderId`, `Customer` e `FullName` existirem com esses nomes no modelo gerado.

## 4. Evitar problemas de serialização
Retornar entidades com navegações pode criar ciclos ou expor dados demais. Prefira projetar para DTOs:
```csharp
var result = await dbContext.Orders
    .AsNoTracking()
    .Select(order => new OrderSummaryDto
    {
        // Preencha com propriedades existentes no seu modelo.
    })
    .ToListAsync();
```

## 5. N+1 e consultas
Evite disparar uma consulta separada para cada item de uma coleção. Use `Include` ou projeções apropriadas e inspecione o SQL gerado. Não habilite lazy loading sem entender seu impacto.

## Exercício
1. Identifique as foreign keys reais na saída da Aula 01.
2. Localize as navegações correspondentes nas entidades geradas.
3. Crie uma consulta que retorne uma entidade relacionada.
4. Projete o resultado para um DTO sem expor a entidade completa.

## Critério de conclusão
Você consegue explicar e consultar os relacionamentos reais do banco sem inventar vínculos inexistentes.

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

