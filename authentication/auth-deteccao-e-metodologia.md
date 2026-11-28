---
title: Auth — Detecção, mapa de fluxo e atores
tags: [auth, autenticacao, deteccao, fluxo, atores, sessao, otp, oauth, metodologia]
upstream: hexbrainai.com (classe AUTH), core-bug-bounty.md, access/access-deteccao-e-metodologia.md
---

# Auth — detecção, mapa de fluxo e atores

> Regra de ouro: **falha de autenticação é provada quando você entra na conta de
> B sem a credencial de B** (senha, OTP, sessão, token) — ou quando a credencial
> de A vira credencial de B. Um `200` no login não é prova: a prova é a **sessão
> de B funcionando**.

## Quando usar

- Primeiro passo de qualquer caçada de auth (`--focus auth`).
- Há fluxo de login, OTP/2FA, reset de senha, OAuth/SSO, sessão/cookie, token.
- Antes de escolher a técnica: o **elo** decide a skill
  (`auth-ato-por-sessao-e-cookie`, `auth-otp-e-2fa-bypass`,
  `auth-password-reset-e-recuperacao`, `auth-bypass-de-login-e-client-side`,
  `auth-token-jwt-e-claims`, `auth-oauth-e-sso-trust`,
  `auth-subdomain-takeover-e-cookie-scope`, `auth-open-redirect-e-token-leak-para-ato`,
  `auth-credenciais-expostas-e-hardcoded`, `auth-rate-limit-e-bruteforce`).

## 1. Mapear o fluxo de autenticação (antes de atacar)

Desenhe cada transição de estado, porque a falha costuma estar **entre** elas:

```
signup → verifica e-mail → login (senha) → OTP/2FA → sessão → troca de e-mail
recuperação: esqueci senha → token/OTP → nova senha → sessão
SSO: /authorize → IdP → /callback (code) → /token → sessão
```

Para cada passo anote: endpoint, parâmetro que identifica o usuário
(`user_id`, `email`, `phone`, `session`), e **o que o servidor confia do cliente**.

## 2. Atores

- **A** — atacante (sua conta).
- **B** — vítima controlada (conta sua com e-mail/telefone que você controla).
- **C** — quando o fluxo envolve admin/IdP, capture a requisição "golden".

Dado único de B (`vitima+auth@…`, telefone dedicado) para provar que a sessão
aberta é de B.

## 3. Onde o fluxo quebra (mapa)

| Elo | Sinal | Skill |
|---|---|---|
| sessão/cookie | cookie vazado, fixação, sem expiração | `auth-ato-por-sessao-e-cookie` |
| OTP/2FA | código na resposta, sem rate limit, cookie removível | `auth-otp-e-2fa-bypass` |
| reset | token vazado, array de e-mails, 0-click | `auth-password-reset-e-recuperacao` |
| login | resposta do servidor manipulável, param parsing | `auth-bypass-de-login-e-client-side` |
| token/JWT | `aud`/`exp`/assinatura não validados | `auth-token-jwt-e-claims` |
| OAuth/SSO | callback, origem, e-mail do IdP | `auth-oauth-e-sso-trust` |
| subdomínio | cookie de SSO em `*.dominio` | `auth-subdomain-takeover-e-cookie-scope` |
| redirect | `returnUrl`/`state` → token | `auth-open-redirect-e-token-leak-para-ato` |
| segredo | token em repo/asar/source map | `auth-credenciais-expostas-e-hardcoded` |
| tentativas | sem throttle, XFF bypass, lockout | `auth-rate-limit-e-bruteforce` |

## 4. Provar o ATO (ordem)

1. **Acessar um recurso autenticado de B** com a sessão obtida (`GET /me`,
   dashboard, dado único de B).
2. **Sessão de B** funcionando por tempo suficiente para uma ação.
3. Se o fluxo só permite leitura, **não é ATO** — registre o primitivo.

## Evidência mínima (`record_finding`)

- `flow` + o elo explorado + os parâmetros usados.
- `evidence`: `GET /me` (ou equivalente) retornando a identidade de B com a
  sessão/cookie/token obtido.
- `control_evidence`: a mesma requisição **sem** a credencial de B falhando; e o
  login legítimo de B funcionando.
- `actors`: A e B, e qual credencial foi trocada.

## Cobertura (`record_coverage`)

- `mapa-fluxo` — passos mapeados?
- `elo` — qual elo testado (sessão/OTP/reset/login/token/OAuth/...)?
- `ato` — sessão de B confirmada?
- `negativos` — elos que resistiram (também é resultado).

## Falsos positivos e kill signals

- `200` no login mas sem sessão utilizável.
- Sessão de B expira antes de qualquer ação.
- A conta "assumida" é a **sua** (A = B).
- Token/OTP de B que você **não** recebeu.
- Diferença só de UI (mensagem de erro diferente), sem sessão.

## Orçamento e parada

- Mapeie o fluxo antes de disparar payloads; a falha está entre passos.
- A prova é a **sessão de B**; sem ela, é primitivo (registre e siga).
- Use sempre B controlada; nunca assuma conta real de terceiro.
