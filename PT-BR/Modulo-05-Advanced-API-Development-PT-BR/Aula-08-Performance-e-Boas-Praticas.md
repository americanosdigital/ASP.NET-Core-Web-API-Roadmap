# Aula 08 — Performance e Boas Práticas

## Objetivo
Encontrar gargalos e melhorar latência, throughput e uso de recursos por meio de medições reproduzíveis.

## Meça antes de otimizar
Registre p50/p95/p99, requisições por segundo, taxa de erros, CPU, memória e duração de consultas SQL. Use ambiente e carga representativos.

## EF Core e SQL Server
- Projete apenas colunas necessárias com `Select`.
- Use `AsNoTracking()` em consultas somente leitura quando apropriado.
- Evite N+1 e inspecione o SQL gerado.
- Use ordenação determinística na paginação.
- Analise plano de execução antes de criar índices.
- Não carregue coleções enormes em memória.

Exemplo ilustrativo:

```csharp
var pageSize = Math.Clamp(request.PageSize, 1, 100);
var page = Math.Max(request.Page, 1);

var items = await dbContext.Products
    .AsNoTracking()
    .OrderBy(product => product.Id)
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .Select(product => new ProductDto(product.Id, product.Name))
    .ToListAsync(cancellationToken);
```

Confirme nomes e tipos reais. Para conjuntos muito grandes, avalie paginação por cursor/keyset.

## I/O, HTTP e concorrência
Use APIs assíncronas para I/O e propague `CancellationToken`. Não use `Task.Run` para mascarar I/O síncrono. Retorne DTOs enxutos, configure timeouts e limites, e considere compressão conforme custo de CPU. Não compartilhe `DbContext` entre operações concorrentes.

## Exercício
Escolha endpoint lento, meça, identifique a causa, faça uma alteração pequena e compare p95, SQL e memória. Registre evidências no GitHub.

## Checklist final
- [ ] Testes unitários e integração executam.
- [ ] Logging estruturado e seguro.
- [ ] Middleware e erros consistentes.
- [ ] Cache com expiração/invalidação.
- [ ] Versionamento documentado.
- [ ] Liveness/readiness configurados.
- [ ] Otimizações baseadas em medições.
- [ ] `SQLRoadmapTrainingDB` preservado; nenhuma mudança de schema sem revisão.
