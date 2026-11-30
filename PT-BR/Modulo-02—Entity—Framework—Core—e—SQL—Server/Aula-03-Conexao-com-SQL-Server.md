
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
# Aula 03 — Configuração da conexão com SQL Server

## Objetivo
Adicionar os pacotes do EF Core e configurar uma connection string sem armazenar credenciais no repositório.

## 1. Verificar o SDK
No terminal:
```bash
dotnet --info
dotnet --list-sdks
```
Confirme que o SDK .NET 10 está instalado e que a solução compila com o SDK disponível.

## 2. Entrar na pasta do projeto
Ajuste o caminho conforme sua solução:
```bash
cd src/SalesManagement.Api
```

## 3. Instalar os pacotes
```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
```

Instale a ferramenta CLI:
```bash
dotnet tool install --global dotnet-ef
```
Se já estiver instalada:
```bash
dotnet tool update --global dotnet-ef
```
Verifique:
```bash
dotnet ef --version
```

Mantenha os pacotes Microsoft.EntityFrameworkCore na mesma versão principal compatível com o target framework. Para este projeto, use a linha EF Core 10.x com .NET 10.

## 4. Criar a connection string em User Secrets
Na pasta do projeto:
```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=SQLRoadmapTrainingDB;Trusted_Connection=True;TrustServerCertificate=True;"
```

Ajuste `Server=localhost` conforme sua instalação. Em instâncias nomeadas, o formato pode ser `Server=localhost\\SQLEXPRESS`. Para autenticação SQL, use usuário e senha apenas em User Secrets ou em um cofre de segredos; nunca no Git.

> `TrustServerCertificate=True` pode ser útil em ambiente local de desenvolvimento, mas não deve ser adotado automaticamente em produção. Em produção, configure TLS/certificados corretamente.

## 5. Registrar a configuração no appsettings.json
O arquivo pode conter uma referência sem segredo, ou simplesmente não conter a connection string, pois User Secrets fornece o valor em desenvolvimento.

Exemplo de `Program.cs` para registrar o contexto (o tipo `SalesDbContext` será criado/gerado nas próximas aulas):
```csharp
using Microsoft.EntityFrameworkCore;
using SalesManagement.Api.Data;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

var connectionString =
    builder.Configuration.GetConnectionString("DefaultConnection")
    ?? throw new InvalidOperationException(
        "Connection string 'DefaultConnection' was not found.");

builder.Services.AddDbContext<SalesDbContext>(options =>
    options.UseSqlServer(connectionString));

var app = builder.Build();

app.MapControllers();

app.Run();
```

Não cole esse arquivo inteiro sobre seu `Program.cs` sem comparar com o conteúdo atual. Preserve registros já existentes, como OpenAPI/Swagger e serviços necessários.

## Exercício
- Configure User Secrets.
- Confirme que `dotnet user-secrets list` mostra a chave (não publique a saída se ela contiver segredo).
- Ainda não tente conectar usando um contexto que não foi gerado.

## Critério de conclusão
Pacotes instalados, ferramenta `dotnet-ef` disponível e connection string armazenada fora do Git.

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

