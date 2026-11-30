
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
# Aula 06 — CRUD com Entity Framework Core

## Objetivo
Implementar operações básicas de leitura, criação, atualização e exclusão usando EF Core de forma assíncrona.

> Os exemplos abaixo pressupõem que a entidade `Customer` e as propriedades indicadas foram confirmadas no scaffold. Ajuste nomes e campos conforme o modelo real. Não copie propriedades presumidas.

## 1. Consultar todos os registros
```csharp
var customers = await dbContext.Customers
    .AsNoTracking()
    .OrderBy(customer => customer.FullName)
    .ToListAsync();
```
`AsNoTracking()` é indicado para consultas somente leitura quando não é necessário acompanhar alterações.

## 2. Consultar por ID
```csharp
var customer = await dbContext.Customers
    .AsNoTracking()
    .FirstOrDefaultAsync(customer => customer.CustomerId == id);
```

## 3. Criar um registro
Receba um DTO validado, mapeie-o para uma entidade e persista:
```csharp
var customer = new Customer
{
    FullName = request.FullName,
    Email = request.Email,
    Phone = request.Phone
};

dbContext.Customers.Add(customer);
await dbContext.SaveChangesAsync();
```
Use somente propriedades que realmente existam e respeite colunas geradas pelo banco, como identity e defaults.

## 4. Atualizar um registro
Busque a entidade, verifique se existe e atualize campos permitidos:
```csharp
var customer = await dbContext.Customers
    .FirstOrDefaultAsync(customer => customer.CustomerId == id);

if (customer is null)
{
    // Retorne 404 Not Found no controller.
}

customer.FullName = request.FullName;
customer.Phone = request.Phone;

await dbContext.SaveChangesAsync();
```
Evite atualizar entidades recebidas diretamente do cliente ou sobrescrever campos que não deveriam ser editáveis.

## 5. Excluir um registro
```csharp
var customer = await dbContext.Customers
    .FirstOrDefaultAsync(customer => customer.CustomerId == id);

if (customer is null)
{
    // Retorne 404 Not Found.
}
else
{
    dbContext.Customers.Remove(customer);
    await dbContext.SaveChangesAsync();
}
```
Uma exclusão pode falhar se houver registros relacionados ou regras de integridade referencial. Verifique o comportamento antes de testar.

## 6. Boas práticas
- Prefira métodos assíncronos (`ToListAsync`, `FirstOrDefaultAsync`, `SaveChangesAsync`).
- Use DTOs e validação.
- Trate não encontrado com HTTP 404.
- Não exponha exceções ou SQL ao consumidor.
- Considere conflitos de unicidade e integridade referencial.
- Não use `SaveChanges` dentro de loops sem necessidade.

## Exercício
Implemente endpoints para listar, consultar por ID e criar clientes. Depois, implemente atualização e exclusão, usando os nomes reais do scaffold.

## Critério de conclusão
CRUD executado localmente com persistência real no SQL Server e respostas HTTP adequadas.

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

