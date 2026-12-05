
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
# Lesson 01 — Introduction to Clean Architecture

## Objectives
- Understand why responsibilities should be separated.
- Identify Domain, Application, Infrastructure, and Api.
- Understand the dependency rule.

## Concept
Clean Architecture organizes software so important business rules are not tied to external details such as a database, web framework, or third-party service. The goal is not to create as many projects as possible; it is to make the system easier to understand, test, and evolve.

## Layers
- **Domain:** core business concepts and rules.
- **Application:** use cases and orchestration.
- **Infrastructure:** EF Core, SQL Server, files, messaging, and integrations.
- **Api:** HTTP endpoints/controllers, configuration, and composition.

## Example flow — POST /api/customers
1. Api receives the request and validates its basic shape.
2. Application executes the create-customer use case.
3. Domain enforces business invariants.
4. An Application contract is fulfilled by an Infrastructure implementation.
5. Api translates the result into `201 Created`, `400 Bad Request`, or another suitable status.

## Main rule
Outer layers may know about inner layers, but inner layers should not depend on outer ones. Domain should not import `DbContext`, `ControllerBase`, or HTTP types.

## What Clean Architecture is not
- It is not the same as microservices.
- It does not require dozens of projects or an interface for every class.
- It does not remove the need to understand SQL or EF Core.
- It does not mean every method needs an abstraction.

## Exercise
Draw the current customer-creation flow in your project. Identify the controller, business rules, and data access. Map each responsibility to a layer.

## Check
Explain why a business rule should not directly depend on SQL Server.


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
