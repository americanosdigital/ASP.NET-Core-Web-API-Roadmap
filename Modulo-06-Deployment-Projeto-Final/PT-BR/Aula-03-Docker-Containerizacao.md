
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

# Módulo 06 — Deployment e Projeto Final
# Aula 03 — Docker e Containerização

## 1. Objetivo

Containerizar a Web API permite empacotar a aplicação e suas dependências de execução em uma imagem reproduzível. O container não substitui práticas de segurança, backup ou observabilidade.

## 2. Dockerfile multi-stage

Crie um `Dockerfile` na raiz do projeto (ajuste o nome e os caminhos do `.csproj`):

```dockerfile
# Build
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY ["MyApi/MyApi.csproj", "MyApi/"]
RUN dotnet restore "MyApi/MyApi.csproj"
COPY . .
WORKDIR /src/MyApi
RUN dotnet publish "MyApi.csproj" -c Release -o /app/publish /p:UseAppHost=false

# Runtime
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080
USER $APP_UID
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

> Use a versão de SDK/runtime compatível com o target framework do seu projeto. Se estiver usando .NET 8 ou .NET 9, ajuste as imagens. Verifique também o suporte a `USER $APP_UID` na imagem escolhida.

## 3. `.dockerignore`

```text
**/bin/
**/obj/
.git/
.vs/
.vscode/
TestResults/
.env
**/secrets*
```

Não copie arquivos locais, credenciais ou resultados de build desnecessários para a imagem.

## 4. Build e execução

```bash
docker build -t myapi:local .
docker run --rm -p 8080:8080 \
  -e ASPNETCORE_ENVIRONMENT=Production \
  -e ConnectionStrings__DefaultConnection="SUA_CONNECTION_STRING" \
  myapi:local
```

A connection string acima é ilustrativa. Evite colocar segredos diretamente no histórico do terminal. Em ambientes reais, injete-os por um mecanismo de secrets apropriado.

Acesse `http://localhost:8080` e teste uma rota da API. Se a aplicação exigir HTTPS ou estiver configurada para outra porta, ajuste o mapeamento e a configuração.

## 5. Docker Compose para desenvolvimento

Exemplo simplificado para API e SQL Server. Senhas de exemplo não devem ser reutilizadas:

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      ASPNETCORE_ENVIRONMENT: Development
      ConnectionStrings__DefaultConnection: "Server=db;Database=MyApiDb;User Id=sa;Password=${SA_PASSWORD};TrustServerCertificate=True"
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: "${SA_PASSWORD}"
    ports:
      - "1433:1433"
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P \"$$MSSQL_SA_PASSWORD\" -C -Q 'SELECT 1' || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10
```

A disponibilidade do caminho `sqlcmd` depende da imagem. Se o health check não funcionar na tag escolhida, ajuste-o conforme a documentação da imagem. `depends_on` com health check ajuda na ordem de inicialização, mas a API ainda deve implementar tentativas/reconexão adequadas.

Crie um `.env` local com `SA_PASSWORD` forte e não o versione. A imagem SQL Server pode exigir recursos de memória específicos.

## 6. Boas práticas

- Prefira imagens oficiais e atualizadas.
- Use multi-stage build para não levar o SDK à imagem final.
- Execute o processo com usuário não-root quando possível.
- Fixe versões de imagem em ambientes controlados e atualize-as regularmente.
- Não grave segredos na imagem nem em camadas.
- Faça scan de vulnerabilidades e reduza a superfície da imagem.

## 7. Exercício

Containerize sua API, execute-a localmente e registre os comandos usados. Teste também o comportamento quando o banco estiver indisponível.

## Referências

- [Containerize a .NET app](https://learn.microsoft.com/dotnet/core/docker/)
- [Docker documentation](https://docs.docker.com/)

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
