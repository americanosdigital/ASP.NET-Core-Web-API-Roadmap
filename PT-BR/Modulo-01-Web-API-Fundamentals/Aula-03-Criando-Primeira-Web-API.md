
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

# Módulo 01 — Fundamentos da Web API
# Aula 03 — Criando a Primeira Web API

## 1. Objetivo
Criar, executar e entender a estrutura inicial de uma aplicação ASP.NET Core Web API.

## 2. Criar a solução e o projeto
No terminal, navegue até sua pasta de trabalho e execute:

```bash
mkdir SalesManagement
cd SalesManagement
dotnet new sln -n SalesManagement
dotnet new webapi -n SalesManagement.Api -f net10.0
dotnet sln add SalesManagement.Api/SalesManagement.Api.csproj
```

> O comando com `-f net10.0` pressupõe que o SDK .NET 10 esteja instalado. Se não estiver, confira `dotnet --list-sdks` e ajuste o target framework à versão disponível, sem misturar versões.

## 3. Abrir e executar
```bash
cd SalesManagement.Api
dotnet restore
dotnet build
dotnet run
```

O terminal exibirá os endereços HTTP/HTTPS em que a aplicação está escutando. Abra o endereço indicado e acrescente o caminho do endpoint de exemplo disponibilizado pelo template, se houver.

Para interromper a aplicação, pressione `Ctrl+C`.

## 4. Entender os arquivos principais
- `Program.cs`: ponto de entrada e configuração dos serviços e do pipeline HTTP.
- `SalesManagement.Api.csproj`: configurações do projeto e target framework.
- `appsettings.json`: configurações não secretas da aplicação.
- `Properties/launchSettings.json`: perfis locais de execução.
- `Controllers/` ou arquivos de endpoints: local onde serão definidos os endpoints, conforme o modelo do template.

A estrutura exata pode variar conforme a versão do SDK e as opções escolhidas no template.

## 5. Exemplo mínimo de endpoint
Em `Program.cs`, uma aplicação baseada em Minimal APIs pode conter:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/api/health", () =>
    Results.Ok(new { status = "Healthy" }));

app.Run();
```

Se o template já tiver conteúdo, adapte o arquivo em vez de manter declarações duplicadas. Execute novamente:

```bash
dotnet run
```

Acesse `GET /api/health`. A resposta esperada é um JSON com `status` igual a `Healthy`.

## 6. Conceitos importantes
- **Build:** compila o projeto.
- **Run:** inicia a aplicação.
- **Endpoint:** endereço HTTP que atende a uma requisição.
- **Pipeline:** sequência de componentes que processam requisições e respostas.

## 7. Checklist
- [ ] Solução criada.
- [ ] Projeto Web API criado.
- [ ] `dotnet restore` executado.
- [ ] `dotnet build` concluído sem erros.
- [ ] Aplicação iniciada com `dotnet run`.
- [ ] Endpoint de saúde testado.

## 8. Próxima aula
Na Aula 04, vamos estudar Controllers e Endpoints e organizar a API para receber requisições HTTP.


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
