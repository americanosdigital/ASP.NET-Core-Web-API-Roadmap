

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
# Aula 01 — Preparação e validação do banco de dados

## Objetivo
Inspecionar o banco `SQLRoadmapTrainingDB` antes de gerar entidades do EF Core. O resultado desta aula será a documentação do schema real: tabelas, colunas, tipos, chaves e relacionamentos.

## 1. Confirmar o banco
No SSMS, abra uma nova consulta e execute:

```sql
SELECT DB_NAME() AS CurrentDatabase;
GO
USE SQLRoadmapTrainingDB;
GO
SELECT DB_NAME() AS ConfirmedDatabase;
GO
```

Confirme que o resultado é `SQLRoadmapTrainingDB`.

## 2. Listar tabelas
```sql
SELECT TABLE_SCHEMA, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE'
ORDER BY TABLE_SCHEMA, TABLE_NAME;
GO
```

## 3. Inspecionar colunas e tipos
```sql
SELECT
    TABLE_SCHEMA,
    TABLE_NAME,
    COLUMN_NAME,
    DATA_TYPE,
    CHARACTER_MAXIMUM_LENGTH,
    NUMERIC_PRECISION,
    NUMERIC_SCALE,
    IS_NULLABLE,
    COLUMN_DEFAULT
FROM INFORMATION_SCHEMA.COLUMNS
ORDER BY TABLE_SCHEMA, TABLE_NAME, ORDINAL_POSITION;
GO
```

## 4. Identificar chaves primárias
```sql
SELECT
    tc.TABLE_SCHEMA,
    tc.TABLE_NAME,
    tc.CONSTRAINT_NAME,
    kcu.COLUMN_NAME
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS AS tc
INNER JOIN INFORMATION_SCHEMA.KEY_COLUMN_USAGE AS kcu
    ON tc.CONSTRAINT_SCHEMA = kcu.CONSTRAINT_SCHEMA
   AND tc.CONSTRAINT_NAME = kcu.CONSTRAINT_NAME
   AND tc.TABLE_SCHEMA = kcu.TABLE_SCHEMA
   AND tc.TABLE_NAME = kcu.TABLE_NAME
WHERE tc.CONSTRAINT_TYPE = 'PRIMARY KEY'
ORDER BY tc.TABLE_SCHEMA, tc.TABLE_NAME, kcu.ORDINAL_POSITION;
GO
```

## 5. Identificar chaves estrangeiras
```sql
SELECT
    fk.name AS ForeignKeyName,
    OBJECT_SCHEMA_NAME(fkc.parent_object_id) AS SchemaName,
    OBJECT_NAME(fkc.parent_object_id) AS TableName,
    COL_NAME(fkc.parent_object_id, fkc.parent_column_id) AS ColumnName,
    OBJECT_SCHEMA_NAME(fkc.referenced_object_id) AS ReferencedSchema,
    OBJECT_NAME(fkc.referenced_object_id) AS ReferencedTable,
    COL_NAME(fkc.referenced_object_id, fkc.referenced_column_id) AS ReferencedColumn
FROM sys.foreign_keys AS fk
INNER JOIN sys.foreign_key_columns AS fkc
    ON fk.object_id = fkc.constraint_object_id
ORDER BY SchemaName, TableName, ForeignKeyName;
GO
```

## 6. Conferir dados de exemplo
Execute somente para tabelas que realmente apareceram na listagem. Exemplo, se `dbo.Customers` e `dbo.Products` existirem:

```sql
SELECT TOP (10) * FROM dbo.Customers;
SELECT TOP (10) * FROM dbo.Products;
GO
```

Não execute consultas para `Orders` ou `OrderItems` antes de confirmar que essas tabelas existem.

## 7. Registrar o resultado
Anote ou salve:
- Nome do schema (por exemplo, `dbo`).
- Nomes exatos das tabelas.
- Colunas, tipos, nulabilidade e valores padrão.
- Chaves primárias e estrangeiras.
- Se existem tabelas sem chave primária ou relacionamentos.

## Entrega da aula
Guarde os resultados das consultas. Eles serão usados na Aula 04 para selecionar as tabelas corretas no comando `dotnet ef dbcontext scaffold`.

**Não avance para o scaffold com nomes presumidos.** Compartilhe os resultados para validar a lista de tabelas e os relacionamentos antes de gerar código.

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

