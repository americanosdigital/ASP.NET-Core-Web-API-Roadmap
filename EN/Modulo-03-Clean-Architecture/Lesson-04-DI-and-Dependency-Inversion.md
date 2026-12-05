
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


# Module 03 — Clean Architecture
# Lesson 04 — Dependency Injection and Dependency Inversion

## Concepts
- **Dependency Inversion Principle (DIP):** high-level policies should not directly depend on low-level details; both should depend on abstractions.
- **Dependency Injection (DI):** supplies dependencies to a class instead of having the class construct them internally.

## Contract in Application
Illustrative example:
```csharp
public interface ICustomerRepository
{
    Task<bool> EmailExistsAsync(string email, CancellationToken cancellationToken);
}
```

## Infrastructure implementation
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
Adapt `SalesDbContext`, `Customers`, and `Email` to your actual schema. This example assumes EF Core and `using Microsoft.EntityFrameworkCore;`.

## Register dependencies
Create an `AddInfrastructure` extension in Infrastructure and register `ICustomerRepository` to `CustomerRepository`. Call the extension from Api's `Program.cs`.

```csharp
services.AddScoped<ICustomerRepository, CustomerRepository>();
```

## Lifetimes
- **Transient:** a new instance each time it is resolved.
- **Scoped:** one instance per scope; commonly suitable for web services using `DbContext`.
- **Singleton:** one instance for the application lifetime; it must be thread-safe.

Do not inject a Scoped service, such as a repository using `DbContext`, directly into a Singleton.

## Exercise
Create an interface in Application, implement it in Infrastructure, and register it in Api. Inject the interface into the application service, not the concrete class.

## Check
Run the API and confirm that the DI container resolves all dependencies.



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
