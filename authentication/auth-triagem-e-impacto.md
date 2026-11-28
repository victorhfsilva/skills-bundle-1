---
title: Auth — Triagem, impacto e disciplina de PoC
tags: [auth, triagem, severidade, ato, impacto, poc, cvss, evidencia, gate]
upstream: hexbrainai.com (classe AUTH), core-triage-validation.md, core-evidence-hygiene.md, core-report-writing.md
---

# Auth — triagem, impacto e disciplina de PoC

> Auth é a classe que mais rende ATO — e a que mais sofre com "quase". Esta skill
> decide: é ATO real? qual o elo? qual a severidade? como provar com o mínimo de
> pegada?

## Quando usar

- Antes de escrever qualquer report de auth.
- Quando você tem um "quase ATO" (bypass de tela, erro diferente, token leak) e
  precisa decidir se vale.
- Para classificar severidade por elo.

## 1. Gate de confirmação

1. Qual **elo** foi quebrado (sessão/OTP/reset/login/token/OAuth/subdomínio/
   redirect/credencial/rate-limit)?
2. Você obteve uma **credencial de B** (sessão, cookie, token, senha)?
3. Você **acessou** um recurso autenticado de B com ela?
4. A prova usa **A** (não B) e **B controlada**?
5. Reproduz de forma **estável**?

Sem (2)+(3), não é ATO — é primitivo (registre no nível correto).

## 2. Severidade por elo

| Elo | Exemplo | Severidade |
|---|---|---|
| Credencial de B + acesso | cookie/token/senha de B funcionando | Critical |
| Reset/passwordless | define senha de B | Critical |
| 2FA bypass | sessão de B sem o 2º fator | Critical/High |
| OAuth/SSO trust | e-mail do IdP não verificado | Critical/High |
| Subdomain takeover + cookie | cookie de B no SP | Critical |
| Credencial hardcoded admin | token com admin | Critical |
| Bypass de tela sem sessão | UI passa, backend nega | não reportar |
| Enumeração | válido/inválido | Low/Medium |
| Rate limit ausente | sem impacto demonstrado | Medium |

## 3. O que eleva a severidade

- **Acesso efetivo** à conta de B (não só bypass de tela).
- **0-click / sem interação** da vítima.
- **Massa** (todos os usuários) e **sem credencial** de B.
- **Admin/infra** alcançável (token de admin, subdomain SSO).
- Bypass de **MFA** ou de **verificação de identidade**.

## 4. Disciplina de PoC

- Sempre **A atacante** + **B vítima controlada** (e-mail/telefone seus).
- Prove o **acesso** (`GET /me` = B), não a mensagem de sucesso.
- **Não** assuma conta real de terceiro; crie B sua.
- Não exfiltre dados; um recurso autenticado basta.
- Redija cookies/tokens/segredos (ver `core-evidence-hygiene.md`).

## 5. Título e impacto (fórmula)

```
<elo> permite account takeover de <conta> via <vetor>
```

Exemplos:

- "Bypass de verificação de e-mail + OAuth permite assumir qualquer conta de
  terceiros que confie no GitLab"
- "OTP de login retornado na resposta da API permite login como qualquer usuário"
- "Token JWT com segredo hardcoded no bundle permite impersonar qualquer cliente
  no Zendesk"
- "Subdomain takeover de `saostatic` + cookie SSO `*.dominio` permite ATO em todos
  os SPs"

Impacto: a conta de B acessada, não "poderia".

## 6. Cadeias (quando pontua mais)

```
email verification bypass → OAuth trust → ATO no terceiro
subdomain takeover → cookie SSO → ATO em *.dominio
open redirect → token no returnUrl → ATO
OTP na resposta → login → troca de e-mail → takeover persistente
credencial hardcoded → admin → RCE
```

Documente cada elo; o impacto é o final.

## Evidência mínima (`record_finding`)

- `gate`: as 5 perguntas respondidas.
- `evidence`: `GET /me` (ou recurso) = B com a credencial obtida.
- `control_evidence`: sem a credencial de B (401); login legítimo de B.
- `actors` + `severity` + `cvss`.
- `cleanup`: sessões/credenciais de teste encerradas.

## Cobertura (`record_coverage`)

- `elo` — qual quebrou?
- `credencial` — de B obtida?
- `acesso` — recurso de B acessado?
- `higiene` — segredos redigidos?
- `cleanup` — sessões encerradas?

## Falsos positivos e kill signals

- Bypass de tela sem sessão de B (backend nega).
- `200` no login sem sessão utilizável.
- A conta "assumida" é a sua (A = B).
- Token/OTP que você **não** recebeu.
- Sessão de B expira antes de qualquer ação.
- "Rate limit ausente" sem brute force demonstrado.

## Orçamento e parada

- Gate antes de escrever: economiza N/A.
- Sem acesso à conta de B, rebaixe para primitivo e siga.
- Prove o mínimo (um recurso); não amplie o dano.
