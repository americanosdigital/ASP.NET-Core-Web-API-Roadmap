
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
# Aula 07 — Swagger e OpenAPI

## 1. Objetivo
Entender a documentação OpenAPI e utilizar Swagger UI para visualizar e testar endpoints.

## 2. OpenAPI e Swagger
- **OpenAPI** é uma especificação padronizada para descrever APIs HTTP.
- **Swagger** é o nome de um conjunto de ferramentas que trabalha com a especificação OpenAPI.
- **Swagger UI** apresenta a documentação em uma interface interativa, quando configurada.

A documentação ajuda desenvolvedores e consumidores a conhecer rotas, parâmetros, modelos, respostas e requisitos de autenticação.

## 3. Verificar o projeto
Os templates ASP.NET Core podem configurar a geração do documento OpenAPI de formas diferentes, dependendo da versão e das opções utilizadas. Confira `Program.cs` e o arquivo `.csproj` antes de adicionar pacotes.

## 4. Configuração com Swashbuckle
Se o projeto ainda não tiver Swagger UI, adicione o pacote:

```bash
dotnet add package Swashbuckle.AspNetCore
```

Em `Program.cs`, configure os serviços e o middleware:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.MapControllers();

app.Run();
```

Se o projeto já possuir configuração OpenAPI, evite registrar serviços ou middlewares duplicados. Ajuste a configuração existente e confira a documentação correspondente à versão do pacote instalado.

## 5. Executar e testar
```bash
dotnet restore
dotnet build
dotnet run
```

No terminal, identifique a URL local da aplicação. Em configuração padrão do Swashbuckle, a interface costuma estar em `/swagger`.

Exemplo:
```text
https://localhost:<porta>/swagger
```

A porta real será informada pelo terminal ou pelo perfil de execução.

## 6. O que observar na interface
- Lista de endpoints.
- Métodos HTTP.
- Parâmetros de rota e query.
- Corpo JSON esperado.
- Códigos de resposta.
- Botão para executar requisições.

## 7. Exercício
1. Abra Swagger UI.
2. Localize `GET /api/customers`.
3. Clique em Try it out e execute.
4. Teste `GET /api/customers/{id}` com um ID existente e outro inexistente.
5. Observe o status code e o corpo da resposta.

## 8. Boas práticas
- Mantenha nomes e descrições claros.
- Documente respostas de sucesso e erro.
- Não publique documentação de endpoints internos sem avaliar o acesso.
- Não inclua segredos nos exemplos.
- Em produção, decida explicitamente se a documentação deve ficar pública ou protegida.

## 9. Checklist
- [ ] Entendi OpenAPI e Swagger.
- [ ] Configurei Swagger UI ou identifiquei a solução OpenAPI já existente.
- [ ] Visualizei os endpoints.
- [ ] Executei uma requisição pela interface.

## 10. Próxima aula
Na Aula 08, vamos organizar os contratos da API usando DTOs e separar os modelos de entrada e saída.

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

