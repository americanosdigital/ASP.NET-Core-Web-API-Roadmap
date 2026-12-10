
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
# Aula 07 — Projeto Final e Checklist de Entrega

## 1. Objetivo

Consolidar os módulos anteriores em uma API documentada, testada, segura e preparada para execução em container e publicação automatizada.

## 2. Escopo sugerido

Construa uma **Task Management API** ou evolua o projeto iniciado nos módulos anteriores. O domínio pode conter:

- Usuários e autenticação.
- Projetos.
- Tarefas associadas a projetos.
- Status, prioridade e datas.
- Paginação, filtros e ordenação.
- Auditoria básica de criação e atualização.

Adapte o domínio ao projeto real. Não implemente funcionalidades apenas para aumentar a quantidade de endpoints.

## 3. Requisitos técnicos

### Arquitetura e persistência
- ASP.NET Core Web API.
- Clean Architecture ou organização em camadas coerente.
- EF Core e SQL Server.
- Migrations revisadas.
- DTOs e validação de entrada.
- Tratamento consistente de erros.

### Segurança
- Autenticação e autorização.
- Senhas armazenadas com hash apropriado, nunca em texto puro.
- Refresh token seguro, se fizer parte do escopo.
- CORS restrito.
- HTTPS e configuração por ambiente.
- Rate limiting conforme necessidade.
- Segredos fora do repositório.

### Qualidade
- Testes unitários para regras de negócio.
- Testes de integração para endpoints críticos.
- Testes de autorização e validação.
- Documentação OpenAPI/Swagger.
- Logs estruturados e health checks.

### Entrega
- Dockerfile funcional.
- `.dockerignore`.
- Workflow CI no GitHub Actions.
- Instruções de execução local.
- Estratégia de publicação e rollback documentada.

## 4. Estrutura sugerida

```text
TaskManagementApi/
├── src/
│   ├── Api/
│   ├── Application/
│   ├── Domain/
│   └── Infrastructure/
├── tests/
│   ├── UnitTests/
│   └── IntegrationTests/
├── .github/
│   └── workflows/
│       └── ci.yml
├── Dockerfile
├── .dockerignore
├── README.md
└── .gitignore
```

A estrutura é uma sugestão. Preserve a organização já adotada no seu repositório se ela estiver consistente.

## 5. Critérios de aceite

- [ ] A solução compila em Release.
- [ ] Os testes passam localmente e no GitHub Actions.
- [ ] A API inicia com configuração externa.
- [ ] Nenhum segredo real está versionado.
- [ ] O banco pode ser preparado seguindo instruções documentadas.
- [ ] Endpoints críticos exigem autenticação/autorização adequadas.
- [ ] Validações e erros possuem respostas consistentes.
- [ ] Docker build e execução foram testados.
- [ ] Health checks e logs estão disponíveis.
- [ ] README explica requisitos, configuração, execução e testes.
- [ ] Estratégia de deployment e rollback está documentada.
- [ ] README possui exemplos de requisições e respostas.

## 6. README do projeto final

Inclua pelo menos:

1. Visão geral e objetivos.
2. Tecnologias utilizadas.
3. Arquitetura e diagrama.
4. Pré-requisitos.
5. Configuração local e User Secrets.
6. Preparação do banco e migrations.
7. Como executar e testar.
8. Como executar via Docker.
9. Endpoints principais e autenticação.
10. Pipeline CI e estratégia de deployment.
11. Limitações conhecidas e melhorias futuras.

## 7. Desafio extra

Escolha uma melhoria que demonstre maturidade técnica, por exemplo:

- OpenTelemetry com exportação de traces.
- Cache distribuído.
- Mensageria com RabbitMQ.
- Testes de carga.
- Deploy blue-green ou canary.
- Infraestrutura como código.

Implemente apenas se conseguir documentar decisões, riscos e como validar o resultado.

## 8. Entrega para o GitHub e portfólio

- Organize o repositório e remova arquivos temporários.
- Inclua screenshots ou exemplos da documentação, sem expor dados sensíveis.
- Adicione instruções claras para recrutadores executarem o projeto.
- Registre decisões técnicas importantes.
- Não publique credenciais, tokens ou dados pessoais.

## 9. Conclusão do roadmap

Ao concluir este módulo, você terá percorrido fundamentos de APIs, persistência, arquitetura, segurança, recursos avançados e deployment. O projeto final deve demonstrar não apenas código, mas também capacidade de testar, documentar, operar e evoluir uma API.

## Referências

- [ASP.NET Core documentation](https://learn.microsoft.com/aspnet/core/)
- [EF Core documentation](https://learn.microsoft.com/ef/core/)
- [Docker documentation](https://docs.docker.com/)
- [GitHub Actions documentation](https://docs.github.com/actions)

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
