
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
# Aula 05 — Repository Pattern e Unit of Work

## Repository
O Repository oferece uma interface orientada ao domínio/aplicação para consultar e persistir dados. A implementação concreta pode usar EF Core.

## Unit of Work
O `DbContext` do EF Core já implementa, em grande parte, o papel de Unit of Work: acompanha alterações e persiste um conjunto delas com `SaveChanges`/`SaveChangesAsync`.

## Exemplo de contrato
```csharp
public interface ICustomerRepository
{
    Task<Customer?> GetByIdAsync(int id, CancellationToken cancellationToken);
    Task AddAsync(Customer customer, CancellationToken cancellationToken);
}
```
Ajuste o tipo de chave e a entidade aos seus modelos reais.

## Boas práticas
- Use `AsNoTracking()` em consultas somente leitura quando apropriado.
- Prefira métodos específicos que expressem necessidades reais.
- Evite um repositório genérico enorme que apenas replique os métodos do EF Core.
- Use transações explícitas quando uma operação exigir atomicidade entre múltiplas gravações.
- Considere concorrência, índices e violações de unicidade.

## Quando não criar abstração
Se uma abstração não melhora testabilidade, isolamento ou clareza, pode ser ruído. EF Core já oferece recursos robustos; não esconda todos eles sem motivo.

## Exercício
Implemente uma consulta de Customer usada por um caso de uso. Compare a consulta rastreada com `AsNoTracking()` e explique a diferença.

## Validação
Confirme que a persistência continua usando `SQLRoadmapTrainingDB` e que nenhum teste altera dados de estudo sem isolamento.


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
