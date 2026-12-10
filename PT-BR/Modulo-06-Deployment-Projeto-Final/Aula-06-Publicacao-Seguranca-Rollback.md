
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
# Aula 06 — Publicação, Segurança Operacional e Rollback

## 1. Objetivo

Publicar uma API com segurança significa controlar quem pode liberar versões, proteger o ambiente, validar a implantação e conseguir recuperar uma versão estável.

## 2. Checklist antes da publicação

- Build Release concluído.
- Testes automatizados aprovados.
- Dependências e imagens atualizadas.
- Segredos configurados no ambiente seguro.
- HTTPS habilitado no ponto de entrada.
- CORS limitado às origens necessárias.
- Autenticação e autorização verificadas.
- Rate limiting configurado conforme o perfil de tráfego.
- Logs e health checks disponíveis.
- Backup e plano de recuperação definidos.
- Migrations revisadas e aprovadas.
- Plano de rollback documentado.

## 3. Processo de publicação

```mermaid
sequenceDiagram
    participant Dev as Desenvolvedor
    participant CI as Pipeline
    participant Stg as Staging
    participant Prod as Produção
    Dev->>CI: Merge aprovado
    CI->>CI: Build e testes
    CI->>Stg: Publica versão
    Stg->>Stg: Smoke tests
    Stg-->>CI: Aprovação
    CI->>Prod: Liberação autorizada
    Prod->>Prod: Health checks e monitoramento
```

## 4. Smoke tests

Smoke tests são verificações rápidas após a implantação. Exemplos:

```bash
curl -i https://api.exemplo.com/health
curl -i https://api.exemplo.com/api/products
```

Use endpoints e dados adequados ao seu sistema. Um endpoint protegido pode responder `401` sem token; isso não significa necessariamente falha da implantação. Valide também uma operação autenticada em ambiente controlado.

## 5. Rollback

Rollback é retornar à versão anterior quando a nova versão apresenta problemas. Um plano deve definir:

1. Quem pode autorizar o rollback.
2. Qual artefato/imagem estável será reutilizado.
3. Como redirecionar o tráfego ou restaurar a versão.
4. Como avaliar compatibilidade com o banco.
5. Como comunicar e registrar o incidente.

**Atenção:** voltar o binário não reverte automaticamente alterações de banco. Prefira migrations compatíveis entre versões e estratégias expand-and-contract. Restore de backup deve ser uma ação planejada, pois pode causar perda de dados posteriores ao backup.

## 6. Segurança operacional

- Princípio do menor privilégio para usuários, serviços e pipelines.
- MFA e proteção de branches para contas de publicação.
- Segredos fora do código e com rotação.
- Imagens e dependências atualizadas.
- Auditoria de releases e alterações de configuração.
- Alertas para falhas, latência e indisponibilidade.
- Procedimento de resposta a incidentes.

## 7. Exercício

Simule um release com falha em staging. Escreva o procedimento para interromper a promoção, identificar a versão estável e recuperar o serviço sem apagar dados.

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
