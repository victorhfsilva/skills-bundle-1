---
title: Auth — Bypass de login e manipulação client-side
tags: [auth, login-bypass, response-tampering, flow-token, param-parsing, client-side, otp, ato]
upstream: hexbrainai.com (HackerOne #1709881 MTN, #770504 Twitter, #2762462 MTN OTP, #114169 Digits HPP, #126522 Digits param, #921780 Snapchat OTP logout)
---

# Auth — Bypass de login e manipulação client-side

> Quando o servidor (ou o cliente) confia no que o navegador reporta sobre o
> sucesso da autenticação, o atacante edita a resposta/parâmetro e "passa" pelo
> login. A prova é a sessão de B, não a tela de sucesso.

## Quando usar

- Login em etapas com `flow_token`/`state`/`challenge` controlado pelo cliente.
- Verificação que depende de `success`/`verified` na resposta.
- Parsers de parâmetro frágeis (HPP, tipo, duplicação).
- Endpoints de OTP/logout com `user_id` no corpo.

## 1. Manipular a resposta do servidor

Twitter #770504: ao trocar e-mail/telefone, o cliente enviava um `flow token` e o
servidor respondia "senha correta/incorreta"; interceptar a resposta e trocar para
a resposta válida (com o mesmo flow token) **bypassava a tela de senha** → troca
de e-mail/telefone → ATO.

MTN #2762462: alterar `{"verified":false}` → `true` na verificação de OTP.

Sinal: a decisão de "autenticado" é tomada no **cliente** com base em um campo da
resposta. Teste interceptar e trocar `false`→`true`, `error`→`ok`.

## 2. `user_id` no endpoint de OTP/logout

Snapchat #921780: `/scauth/otp/droid/logout` recebia `user_id`; trocar pelo da
vítima devolvia um OTP **da vítima** → login como vítima. O `user_id` vazava em
"friends request".

```json
POST /scauth/otp/droid/logout {"user_id":"ID_DA_VITIMA"}
→ {"user_id":"ID_DA_VITIMA","otp_token":"..."}
```

Teste: endpoints de OTP/logout/login que aceitam `user_id`/`email` e devolvem
token — troque pelo da vítima.

## 3. Bypass por parâmetro de sucesso

MTN #1709881: backend confiava no `value:false` do cliente; trocar para
`value:true` autenticava como qualquer usuário (com senha errada). Teste: adicione
`success:true`, `verified:true`, `authenticated:true` ao corpo.

## 4. Param parsing / HPP (Digits)

- Digits #114169: bypass de host validation via **HTTP Parameter Pollution**.
- Digits #126522: **parsing incorreto de parâmetro** na autenticação web.

Teste: parâmetro duplicado (`?a=ok&a=evil`), tipo (`"1"` vs `1`), array
(`a[]=1`), encoding, ordem.

## 5. Confirmar

| Bypass | Prova |
|---|---|
| response tampering | sessão de B aberta após "editar" a resposta |
| user_id | token de B → login em B |
| success flag | `GET /me` = B |
| HPP/parsing | acesso a recurso de B |

## Evidência mínima (`record_finding`)

- `endpoint` + o campo/parâmetro manipulado (request ou **response**).
- `evidence`: `GET /me` = B, ou recurso de B acessível após o bypass.
- `control_evidence`: o fluxo normal exigindo a senha/OTP correta de B.
- `impact`: conta de B.

## Cobertura (`record_coverage`)

- `response` — resposta manipulável?
- `user_id` — identificador controlável no OTP/logout?
- `success-flag` — campo de sucesso aceito?
- `parsing` — HPP/tipo/dup?
- `ato` — B confirmado?

## Falsos positivos e kill signals

- Decisão de auth é **server-side** (editar a resposta não muda o backend).
- `user_id` sobrescrito pela sessão no servidor.
- `success:true` ignorado (validado no backend).
- Sessão de B não abre (só mensagem muda).
- Bypass só na UI (redirect) sem sessão.

## Orçamento e parada

- Teste `user_id` no OTP e o response tampering primeiro.
- A prova é a sessão de B; sem ela, registre o primitivo.
- Use B controlada; não assuma conta real.
