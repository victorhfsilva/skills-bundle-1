---
title: Auth — Reset de senha e recuperação de conta
tags: [auth, password-reset, recuperacao, token, array, 0-click, passwordless, sms, otp, ato]
upstream: hexbrainai.com (HackerOne #173551 Uber token, #143717 Uber passwordless, #703972 pixiv no limit, #3228888 Mars, #2443228 TikTok recovery, #1581240 Taxjar invite token, #1089467 New Relic email change, #1245762 Zenly SMS)
---

# Auth — reset de senha e recuperação de conta

> A recuperação é o caminho mais curto para ATO: quem controla o token/OTP da
> vítima define a senha dela. Falhas: token vazado, array de e-mails, brute force
> sem limite, endpoint "passwordless" que aceita telefone alheio, recuperação que
> aceita parâmetro controlável.

## Quando usar

- "Esqueci a senha", "recuperar conta", "signup sem senha" (passwordless), SMS.
- Você vê `reset_token`, `code`, `token`, `phoneNumber`, `email` no fluxo.
- O reset aceita identificador (`email`, `phone`, `user_id`) do cliente.

## 1. Token/link de reset vazado

Uber #173551: o token de reset vazava (Referer/log) → ATO. Taxjar #1581240: o
**token de convite** vazava na requisição de exclusão de convite → IDOR → ATO.

Teste: cada resposta/redirect que carrega `token` — o token aparece em URL, log,
Referer, página de terceiros?

## 2. Endpoint passwordless aceita identificador alheio

Uber #143717: `/rt/users/passwordless-signup` aceitava `phoneNumberE164` da vítima
+ `newPassword` do atacante → **define a senha de qualquer usuário** só com o
telefone.

```http
POST /rt/users/passwordless-signup
{"phoneNumberE164":"+5511...", "newPassword":"atacante123"}
```

Teste: troque o telefone/e-mail pelo da vítima e veja se a senha é aceita.

## 3. Sem rate limit no código de reset

pixiv #703972: o passo final de reset verificava o código de 6 dígitos **sem**
limite de submissões → brute force → reset de qualquer conta. Ver
`auth-rate-limit-e-bruteforce`.

## 4. Array/parsing de e-mail

Ver `access-password-reset-e-recuperacao` (GitLab #2293343, Upserve #322985): o
reset aceita array `["vitima","atacante"]` e entrega o link ao atacante.

## 5. Recuperação com parâmetro controlável (0-click)

Mars #3228888: ATO no reset. TikTok #2443228: recuperação com "improper parameter
handling" → ATO só com o username. Zenly #1245762: fluxo de SMS.

Teste: cada parâmetro de identificação (`user_id`, `username`, `email`) trocado
pela vítima, mantendo sua sessão.

## 6. Troca de e-mail + reset encadeados

New Relic #1089467: troca de e-mail (sem re-auth) + forgot password → ATO. Ver
`access-email-verification-e-sso`.

## 7. Confirmar o ATO

| Vetor | Prova |
|---|---|
| token vazado | nova senha + login em B |
| passwordless | senha definida + login em B |
| brute force | código acertado + login em B |
| parâmetro | reset aplicado em B |

## Evidência mínima (`record_finding`)

- `endpoint` do reset/recuperação + payload.
- `evidence`: link/token/OTP de B obtido **e** login em B com a senha nova.
- `control_evidence`: o fluxo normal exigindo o token na caixa de B.
- `chain`: recuperação → nova senha → login.

## Cobertura (`record_coverage`)

- `token` — vazado?
- `passwordless` — identificador alheio aceito?
- `rate-limit` — brute force viável?
- `array` — array/parsing?
- `parametro` — `user_id`/`username` controlável?
- `ato` — login em B?

## Falsos positivos e kill signals

- Token exige clique na caixa de B e você não o recebe.
- Passwordless exige OTP do telefone da vítima.
- Rate limit/lockout presente.
- `user_id` ignorado (backend usa sessão).
- Reset de **sua** conta (não é falha).

## Orçamento e parada

- Teste passwordless e array primeiro (baratos).
- A prova é login em B; sem isso, é primitivo (token leak) — registre e siga.
- Use B controlada; nunca assuma conta real.
