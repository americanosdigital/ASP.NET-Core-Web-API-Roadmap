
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

# Module 06 — Deployment and Final Project
# Lesson 07 — Final Project and Delivery Checklist

## 1. Goal

Bring the previous modules together in an API that is documented, tested, secure, and ready for container execution and automated delivery.

## 2. Suggested scope

Build a **Task Management API** or evolve the project started in earlier modules. The domain may include:

- Users and authentication.
- Projects.
- Tasks associated with projects.
- Status, priority, and due dates.
- Pagination, filtering, and sorting.
- Basic creation and update auditing.

Adapt the domain to your actual project. Do not add features only to increase the endpoint count.

## 3. Technical requirements

### Architecture and persistence
- ASP.NET Core Web API.
- Clean Architecture or a consistent layered design.
- EF Core and SQL Server.
- Reviewed migrations.
- DTOs and input validation.
- Consistent error handling.

### Security
- Authentication and authorization.
- Passwords stored using an appropriate hash, never in plain text.
- Secure refresh tokens, if in scope.
- Restricted CORS.
- HTTPS and environment-based configuration.
- Rate limiting where appropriate.
- Secrets excluded from source control.

### Quality
- Unit tests for business rules.
- Integration tests for critical endpoints.
- Authorization and validation tests.
- OpenAPI/Swagger documentation.
- Structured logs and health checks.

### Delivery
- Working Dockerfile.
- `.dockerignore`.
- GitHub Actions CI workflow.
- Local setup instructions.
- Documented release and rollback strategy.

## 4. Suggested structure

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

This is a suggestion. Keep your existing repository structure if it is already consistent.

## 5. Acceptance criteria

- [ ] The solution builds in Release.
- [ ] Tests pass locally and in GitHub Actions.
- [ ] The API starts with external configuration.
- [ ] No real secret is committed.
- [ ] The database can be prepared using documented instructions.
- [ ] Critical endpoints require appropriate authentication/authorization.
- [ ] Validation and errors return consistent responses.
- [ ] Docker build and run have been tested.
- [ ] Health checks and logs are available.
- [ ] README explains prerequisites, configuration, execution, and tests.
- [ ] Deployment and rollback strategies are documented.
- [ ] README includes request and response examples.

## 6. Final project README

Include at least:

1. Overview and goals.
2. Technologies.
3. Architecture and diagram.
4. Prerequisites.
5. Local configuration and User Secrets.
6. Database setup and migrations.
7. How to run and test.
8. How to run with Docker.
9. Main endpoints and authentication.
10. CI pipeline and deployment strategy.
11. Known limitations and future improvements.

## 7. Extra challenge

Choose one improvement that demonstrates engineering maturity, such as:

- OpenTelemetry trace export.
- Distributed cache.
- RabbitMQ messaging.
- Load testing.
- Blue-green or canary deployment.
- Infrastructure as code.

Only implement it if you can document the decisions, risks, and validation approach.

## 8. GitHub and portfolio delivery

- Organize the repository and remove temporary files.
- Include screenshots or documentation examples without exposing sensitive data.
- Provide clear instructions so reviewers can run the project.
- Record important technical decisions.
- Never publish credentials, tokens, or personal data.

## 9. Roadmap conclusion

After this module, you will have covered API fundamentals, persistence, architecture, security, advanced features, and deployment. The final project should demonstrate not only coding, but also the ability to test, document, operate, and evolve an API.

## References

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
