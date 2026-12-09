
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


# Módulo 05 — Desenvolvimento Avançado de APIs
# Aula 05 — Caching

## Objetivo
Reduzir trabalho repetido e latência sem comprometer consistência ou isolamento de usuários.

## Tipos
- `IMemoryCache`: local a uma instância.
- `IDistributedCache`: compartilhado entre instâncias (por exemplo, Redis).
- Output caching: cache de respostas HTTP.
- Cache HTTP de cliente/proxy: controlado por headers.

## Cache em memória

```csharp
builder.Services.AddMemoryCache();
```

Exemplo ilustrativo:

```csharp
public sealed class CatalogService(
    IMemoryCache cache,
    IProductRepository repository)
{
    public async Task<IReadOnlyList<ProductDto>> GetProductsAsync(
        CancellationToken cancellationToken)
    {
        return await cache.GetOrCreateAsync(
            "catalog:products",
            async entry =>
            {
                entry.AbsoluteExpirationRelativeToNow =
                    TimeSpan.FromMinutes(2);
                return await repository.GetAllAsync(cancellationToken);
            }) ?? [];
    }
}
```

Adapte tipos e métodos ao projeto. Defina invalidação após criação, edição e exclusão.

## Output e cache distribuído
ASP.NET Core oferece output caching via `AddOutputCache`, `UseOutputCache` e políticas de endpoint. Confirme a API da versão utilizada. `IDistributedCache` requer serialização, chaves com namespace, expiração, política de falha e invalidação.

Nunca compartilhe respostas personalizadas/autenticadas entre usuários. Considere tenant, permissões, idioma e headers. Não armazene tokens ou dados sensíveis sem análise de segurança.

## Cache HTTP
Use `Cache-Control` deliberadamente. Respostas privadas podem exigir `private` ou `no-store`; dados públicos estáveis podem permitir cache compartilhado.

## Exercício
Cacheie uma consulta pública de catálogo por curto período. Meça chamadas ao repositório e invalide a chave ao atualizar o catálogo.

## Checklist
- [ ] Dados apropriados selecionados.
- [ ] TTL definido.
- [ ] Invalidação planejada.
- [ ] Chaves isolam usuários/tenants.
- [ ] Falha do cache tem comportamento controlado.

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

