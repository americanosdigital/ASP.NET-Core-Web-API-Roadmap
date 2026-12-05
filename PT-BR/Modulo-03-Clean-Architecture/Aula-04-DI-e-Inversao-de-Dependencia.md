
--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
<p>## ☕ Apoie o meu trabalho</p>
<p>## ☕ Support my work</p>

<p>Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>
<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; &nbsp; &nbsp; &nbsp;
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------

# Módulo 03 — Clean Architecture
# Aula 04 — Dependency Injection e Inversão de Dependência

## Conceitos
- **Dependency Inversion Principle (DIP):** políticas de alto nível não devem depender diretamente de detalhes de baixo nível; ambos dependem de abstrações.
- **Dependency Injection (DI):** fornece dependências a uma classe, em vez de ela própria construí-las.

## Contrato na Application
Exemplo ilustrativo:
```csharp
public interface ICustomerRepository
{
    Task<bool> EmailExistsAsync(string email, CancellationToken cancellationToken);
}
```

## Implementação na Infrastructure
```csharp
public sealed class CustomerRepository : ICustomerRepository
{
    private readonly SalesDbContext _context;

    public CustomerRepository(SalesDbContext context)
        => _context = context;

    public Task<bool> EmailExistsAsync(
        string email,
        CancellationToken cancellationToken)
    {
        return _context.Customers
            .AnyAsync(x => x.Email == email, cancellationToken);
    }
}
```
Ajuste `SalesDbContext`, `Customers` e `Email` ao esquema real. O exemplo pressupõe EF Core e `using Microsoft.EntityFrameworkCore;`.

## Registro de dependências
Na Infrastructure, crie uma extensão `AddInfrastructure` e registre `ICustomerRepository` para `CustomerRepository`. Na Api, chame essa extensão em `Program.cs`.

```csharp
services.AddScoped<ICustomerRepository, CustomerRepository>();
```

## Ciclos de vida
- **Transient:** nova instância a cada resolução.
- **Scoped:** uma instância por escopo; normalmente adequado a serviços que usam `DbContext` em aplicações web.
- **Singleton:** uma instância durante a vida da aplicação; precisa ser segura para uso concorrente.

Não injete um serviço Scoped, como um repositório que usa `DbContext`, diretamente em um Singleton.

## Exercício
Crie uma interface na Application, implemente-a na Infrastructure e registre-a na Api. Injete a interface no serviço de aplicação, não a classe concreta.

## Validação
Execute a API e confirme que o container resolve as dependências sem erro.
 

--------------------------------------------------------------------------------------------------------------------------------------------------
<div>
<p>## ☕ Apoie o meu trabalho</p>
<p>## ☕ Support my work</p>

<p>Se você acha este projeto útil e gostaria de apoiar o meu aprendizado contínuo e as minhas contribuições para projetos de código aberto (open source), considere me pagar um café!</p>
<p>If you find this project useful and would like to support my ongoing learning and my contributions to open-source projects, please consider buying me a coffee!</p>

<p align="center">
<a href="https://www.paypal.com/donate/?hosted_button_id=YUM9WDEBUMNXL">
<img src="https://img.shields.io/badge/PayPal-Donate-0070BA?style=for-the-badge&logo=paypal&logoColor=white" alt="Doar pelo PayPal">
</a>
&nbsp; &nbsp; &nbsp; &nbsp;
<a href="https://www.buymeacoffee.com/americanosdigital" target="_blank">
<img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=americanosdigital&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" alt="Me pague um café">
</a>
</p>

<p>Obrigado pelo seu apoio! ❤️</p>
<p>Thank you for your support! ❤️</p>

</div>
</a>
</div>

</div>
--------------------------------------------------------------------------------------------------------------------------------------------------
