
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
# Aula 05 — DbContext e entidades geradas

## Objetivo
Entender o contexto gerado, configurar o ciclo de vida e consultar os metadados das entidades sem modificar o schema.

## 1. Papel do DbContext
O `SalesDbContext` representa uma sessão de trabalho com o banco. Ele:
- expõe conjuntos de entidades por `DbSet`;
- gerencia consultas e alterações;
- acompanha mudanças;
- coordena operações `SaveChanges` e `SaveChangesAsync`.

## 2. Registro no Program.cs
Após o scaffold, confirme que o namespace e o nome do contexto correspondem aos arquivos gerados:

```csharp
builder.Services.AddDbContext<SalesDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));
```

O `AddDbContext` registra o contexto como Scoped por padrão, adequado ao ciclo de vida de uma requisição HTTP.

## 3. Não confundir entidade com DTO
- Entidade: modelo persistido e mapeado ao banco.
- DTO: formato de entrada/saída da API.
- ViewModel: modelo de apresentação, quando aplicável.

Não retorne diretamente entidades do banco em endpoints públicos. DTOs ajudam a controlar os campos expostos e evitam ciclos de navegação em serialização.

## 4. Verificar conectividade
Depois de registrar o contexto, um teste simples pode verificar a conexão:

```csharp
var canConnect = await dbContext.Database.CanConnectAsync();
```

Use isso em um endpoint de diagnóstico protegido ou em um teste local, sem expor detalhes internos do banco ao cliente.

## 5. Consultar metadados
É possível inspecionar entidades mapeadas pelo contexto:

```csharp
var entityTypes = dbContext.Model.GetEntityTypes();

foreach (var entityType in entityTypes)
{
    Console.WriteLine(entityType.Name);
}
```

## Exercício
1. Localize `SalesDbContext`.
2. Identifique os `DbSet` gerados.
3. Confira como as chaves e relacionamentos foram configurados.
4. Execute uma verificação de conectividade em ambiente local.

## Critério de conclusão
Você sabe localizar o contexto, explicar seu papel e diferenciar entidades persistidas de DTOs da API.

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

