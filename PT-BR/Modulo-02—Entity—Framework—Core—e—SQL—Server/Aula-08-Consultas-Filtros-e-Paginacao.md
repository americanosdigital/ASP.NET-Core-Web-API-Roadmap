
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
# Aula 08 — Consultas, filtros e paginação

## Objetivo
Criar consultas eficientes com LINQ, filtros opcionais, ordenação e paginação.

## 1. Filtro
Exemplo para produtos, se a entidade e propriedades existirem:
```csharp
var query = dbContext.Products.AsNoTracking();

if (onlyActive)
{
    query = query.Where(product => product.IsActive);
}

if (!string.IsNullOrWhiteSpace(search))
{
    query = query.Where(product =>
        product.ProductName.Contains(search));
}
```

## 2. Ordenação
```csharp
query = query
    .OrderBy(product => product.ProductName)
    .ThenBy(product => product.ProductId);
```
Inclua uma ordenação estável para que os resultados não mudem arbitrariamente entre páginas.

## 3. Paginação
```csharp
var pageNumber = Math.Max(request.PageNumber, 1);
var pageSize = Math.Clamp(request.PageSize, 1, 100);

var totalItems = await query.CountAsync();

var items = await query
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync();
```

## 4. DTO de resposta paginada
```csharp
public sealed class PagedResult<T>
{
    public IReadOnlyList<T> Items { get; init; } = [];
    public int PageNumber { get; init; }
    public int PageSize { get; init; }
    public int TotalItems { get; init; }
    public int TotalPages =>
        (int)Math.Ceiling(TotalItems / (double)PageSize);
}
```

Monte o resultado:
```csharp
var response = new PagedResult<ProductResponseDto>
{
    Items = items.Select(product => new ProductResponseDto
    {
        // Mapear as propriedades permitidas do modelo real.
    }).ToList(),
    PageNumber = pageNumber,
    PageSize = pageSize,
    TotalItems = totalItems
};
```

## 5. Boas práticas de desempenho
- Projete apenas as colunas necessárias com `Select`.
- Use `AsNoTracking` em leitura.
- Aplique filtros antes de `ToListAsync`.
- Limite o tamanho máximo da página.
- Evite carregar tabelas inteiras sem necessidade.
- Verifique índices existentes antes de propor novos índices.
- Use `ToQueryString()` para inspecionar SQL durante desenvolvimento.

## Exercício final do módulo
Implemente uma consulta paginada para uma das tabelas confirmadas (por exemplo, `Products`, caso exista), com filtro e ordenação. Teste diferentes páginas e tamanhos.

## Checklist de conclusão
- [ ] Banco existente validado.
- [ ] Pacotes EF Core instalados.
- [ ] Connection string fora do Git.
- [ ] Scaffold executado com tabelas confirmadas.
- [ ] `DbContext` registrado.
- [ ] Consultas assíncronas funcionando.
- [ ] CRUD testado em tabelas existentes.
- [ ] Relacionamentos confirmados e consultados.
- [ ] Filtros e paginação implementados.

**Próximo módulo:** Módulo 03 — Arquitetura e Boas Práticas / Clean Architecture.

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

