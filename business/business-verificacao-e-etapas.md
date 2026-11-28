---
title: Business Logic — Verificação, etapas e aprovação
tags: [business, verificacao, etapa, aprovacao, otp, skip, moderation, onboarding, status, confianca]
upstream: hexbrainai.com (HackerOne #2588329 inDrive OTP 0000, #3255473 Hover OTP, #1543159 Reddit approval, #1861487 inDrive moderation, #894569 GitLab pipeline, #3329310 Basecamp bot auth)
---

# Business Logic — verificação, etapas e aprovação

> Fluxos com **etapas obrigatórias** (verificar e-mail/telefone, aprovação de
> admin, onboarding) são puláveis quando o cliente controla o passo/estado. A
> prova é completar a ação **sem** a etapa.

## Quando usar

- Verificação de telefone/e-mail, aprovação de conteúdo/vaga/conta, onboarding
  com etapas.
- Você vê `verified`, `status`, `step`, `code`, `approval`, `MODERATION`.
- O passo final é um request separado do inicial.

## 1. Pular a etapa de verificação

- Hover #3255473: remover o parâmetro `code` no signup → conta criada sem OTP.
- inDrive #2588329: OTP `0000` aceito para **qualquer** número → adiciona telefone
  alheio → ATO.

```json
{"phone":"+...", "code":"0000"}     // aceito
{"phone":"+...", "code":""}         // aceito sem verificar
```

Teste: remover `code`/`otp`; `0000`/`null`/`""`; pular o request de verificação e
chamar o de "concluir".

## 2. Forçar estado final (aprovação)

Reddit #1543159: aprovar admin/aprovação e mudar status efetivo sem pagamento.
inDrive #1861487: `status:"ACTIVE"` pulando moderação (ver
`access-bfla-funcoes-e-endpoints`).

```json
{"status":"APPROVED"}   {"status":"ACTIVE"}   {"verified":true}
```

## 3. Verificação de domínio/e-mail em fluxo de negócio

- Bypass de verificação de domínio corporativo (ver
  `access-email-verification-e-sso`).
- `monitor.mozilla.org` #2712583: bypass de verificação de e-mail no monitor.

## 4. Pipeline/automação como etapa confiável

GitLab #894569: `CI_JOB_TOKEN` de um projeto espelhado rodava pipeline como outro
usuário → clonar repo privado. Basecamp #3329310: bot sem auth impersonava
usuário em mensagens.

Teste: tokens de CI/bot/integração que herdam identidade de outro usuário.

## 5. Confirmar

| Prova | Como |
|---|---|
| OTP | conta/telefone verificado sem código válido |
| skip | ação concluída sem a etapa |
| status | item ACTIVE/APPROVED sem aprovação |
| token | pipeline/bot age como B |

## Evidência mínima (`record_finding`)

- `fluxo` + a etapa pulada + payload.
- `evidence`: recurso/estado final alcançado sem a etapa (conta verificada, item
  publicado, repo acessado).
- `control_evidence`: o fluxo normal exigindo a etapa (OTP correto/aprovação).
- `impact`: o que a etapa protegia.

## Cobertura (`record_coverage`)

- `otp` — `0000`/vazio/ausente?
- `skip` — request final sem verificação?
- `status` — ACTIVE/APPROVED forçado?
- `token` — CI/bot impersona?
- `impacto` — ação concluída.

## Falsos positivos e kill signals

- Verificação validada server-side (código ausente → 400).
- `status` sobrescrito no backend.
- Etapa exigida mesmo com request direto.
- Token de CI com escopo correto.
- Ação só na UI, sem persistência.

## Orçamento e parada

- Teste remover o parâmetro de verificação e o `0000` primeiro.
- Prove a ação concluída (conta/item/repo), não só o status.
- Use conta controlada; reverta itens publicados.
