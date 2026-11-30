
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
# Aula 04 — Database First: Scaffold do banco existente

## Objetivo
Gerar as classes de entidade e o `DbContext` a partir das tabelas reais de `SQLRoadmapTrainingDB`.

## 1. Pré-condições obrigatórias
Antes de executar:
- Conclua a Aula 01.
- Confirme o schema e os nomes exatos das tabelas.
- Confirme as chaves primárias e estrangeiras.
- Faça backup do banco se ele contiver dados importantes.
- Confirme que a connection string funciona e que o usuário tem permissão de leitura do schema.

## 2. Executar o scaffold
Na pasta `src/SalesManagement.Api`, use um comando como o seguinte. **Substitua os nomes de tabela pelos nomes confirmados na Aula 01.** Remova os parâmetros `--table` de tabelas que não existirem.

```bash
dotnet ef dbcontext scaffold "Name=ConnectionStrings:DefaultConnection" Microsoft.EntityFrameworkCore.SqlServer --context SalesDbContext --context-dir Data --output-dir Models/Database --table Customers --table Products --no-onconfiguring
```

Se `Orders` e `OrderItems` existirem e estiverem confirmadas, acrescente:
```text
--table Orders --table OrderItems
```

Se as tabelas estiverem em outro schema, informe-o explicitamente conforme a sintaxe aceita pela ferramenta, por exemplo `--schema dbo`, e confira o resultado.

## 3. O que o comando faz?
- `dbcontext scaffold`: lê o schema do banco e gera o modelo.
- `Name=ConnectionStrings:DefaultConnection`: usa a configuração da aplicação.
- `Microsoft.EntityFrameworkCore.SqlServer`: provider SQL Server.
- `--context SalesDbContext`: nome do contexto gerado.
- `--context-dir Data`: pasta do contexto.
- `--output-dir Models/Database`: pasta das entidades geradas.
- `--table`: limita as tabelas incluídas.
- `--no-onconfiguring`: evita gravar a connection string no código gerado.

## 4. Revisar os arquivos
Confira:
- Se todas as entidades esperadas foram geradas.
- Se tipos C# correspondem aos tipos SQL.
- Se propriedades nullable refletem a nulabilidade.
- Se chaves e relacionamentos foram mapeados.
- Se o contexto contém `DbSet` para as tabelas selecionadas.
- Se não existe connection string gravada no código.

## 5. Repetir o scaffold
Ao atualizar o modelo, o scaffold pode sobrescrever arquivos gerados. Faça commit antes de repetir e evite editar diretamente as entidades geradas. Para personalizações, prefira classes `partial`, configurações adicionais e DTOs.

## Exercício
Execute o scaffold somente depois de validar os nomes reais. Registre o comando final utilizado e a lista de arquivos gerados.

## Critério de conclusão
O projeto contém `SalesDbContext` e entidades mapeadas ao schema existente, sem migrations ou alterações no banco.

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

