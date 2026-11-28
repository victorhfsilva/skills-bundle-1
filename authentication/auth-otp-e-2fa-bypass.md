---
title: Auth — OTP e bypass de 2FA
tags: [auth, otp, 2fa, mfa, bypass, brute-force, codigo-na-resposta, cookie-removivel, response-tampering, trust-device]
upstream: hexbrainai.com (HackerOne #921780 Snapchat OTP, #2635315 MTN OTP leak, #897385 Glassdoor blank, #2315420 Drugs.com cookie, #3329361 SingleStore, #810880 Helium, #2762462 MTN response, #2885636 Drugs.com email change, #766578 Affirm no expiry)
---

# Auth — OTP e bypass de 2FA

> 2FA só protege se o segundo fator **não** for controlável/observável pelo
> atacante. Ela quebra quando o código vaza na resposta, é aceito em branco, o
> cookie de "pré-2FA" é removível, a resposta do servidor é manipulável, ou não há
> rate limit.

## Quando usar

- Login com OTP (e-mail/SMS), TOTP, "trust this device", verificação de telefone.
- Fluxo: senha → tela de OTP → sessão.
- Você vê `otp`, `code`, `mfaToken`, `bb_refresh`, `PHPSESSID` no tráfego.

## 1. OTP na resposta / previsível

MTN #2635315: o OTP vinha **na resposta da API** → qualquer número de telefone
verificável. Sinal: resposta do request de OTP contém `code`/`otp`.

```json
POST /api/otp/request {"phone":"+..."}
→ {"otp":"123456"}     # vazou
```

Teste: peça OTP para B e leia a resposta — se o código aparece, é bypass total.

## 2. Código em branco / nulo

Glassdoor #897385: 2FA bypass enviando código **em branco**.

```json
{"code":""}      {"code":null}      {"code":0}
```

Teste variações: vazio, `null`, `000000`, `-1`, tipo diferente (número vs string).

## 3. Cookie de pré-2FA removível

Drugs.com #2315420: apagar o cookie `bb_refresh` na tela de OTP permitia logar
**sem** o segundo fator.

Teste: na tela de OTP, remova/altere cookies (`bb_refresh`, `PHPSESSID`,
`bb_sessionhash`) e recarregue.

## 4. Manipulação da resposta do servidor

MTN #2762462: interceptar a resposta de verificação e alterar
`{"verified":false}` → `true` → o cliente segue como logado.

Sinal: verificação é **client-side** com base em `success`/`verified` na resposta.
Teste trocar `false`→`true`, `200`→`302` na resposta.

## 5. Ausência de rate limit / token sem expiração

- SingleStore #3329361: brute force do `mfaToken` (6 dígitos) sem lockout.
- Affirm #766578: token de login **sem expiração** → brute force do OTP/PIN.
- pixiv #703972: reset sem limite de submissões → 6 dígitos brute force.

Ver `auth-rate-limit-e-bruteforce` para o método.

## 6. Vínculo de 2FA a outra conta / trust device

- Helium #810880: `POST /api/2fa` com `user_id` da vítima **vinculava** o 2FA do
  atacante à conta dela → login só com o código.
- Drugs.com #2885636: "trust device" + troca de e-mail mantinha sessão de B sem
  novo OTP.

Teste: no endpoint de vínculo de 2FA, troque o `user_id`/`email` pela vítima.

## 7. Confirmar o ATO

| Bypass | Prova |
|---|---|
| OTP na resposta | usar o código para logar em B |
| branco/null | sessão de B aberta |
| cookie removido | dashboard de B |
| response tampering | login segue para B |
| vínculo 2FA | login em B só com o código |

## Evidência mínima (`record_finding`)

- `fluxo` + o passo burlado + payload.
- `evidence`: `GET /me` = B após o bypass.
- `control_evidence`: o fluxo normal exigindo o OTP correto; e o OTP de B (que
  você não tem) falhando.
- `impact`: conta de B.

## Cobertura (`record_coverage`)

- `codigo-resposta` — OTP vaza?
- `branco` — `""`/`null` aceitos?
- `cookie` — remover cookie burla?
- `response` — resposta manipulável?
- `rate-limit` — brute force viável?
- `vinculo` — 2FA vinculável a outra conta?

## Falsos positivos e kill signals

- OTP validado **server-side** (resposta manipulada é ignorada).
- Código expira em segundos e é de uso único.
- Rate limit/lockout presente.
- Cookie removido leva de volta ao login.
- OTP na resposta é de um fluxo de **teste**/sandbox.

## Orçamento e parada

- Teste primeiro OTP-na-resposta e branco/null (baratos e frequentes).
- Para brute force, confirme ausência de lockout com poucas tentativas.
- A prova é a sessão de B; sem ela, registre o primitivo.
