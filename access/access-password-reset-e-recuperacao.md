---
title: Access Control — Reset de senha e recuperação de conta
tags: [access, password-reset, recuperacao, array-injection, 0-click, token, jwt, account-takeover]
upstream: hexbrainai.com (HackerOne #2293343 GitLab, #322985 Upserve, #2831902 Remitly, #1888915 Mattermost, #391217 Valve)
---

# Access Control — reset de senha e recuperação de conta

> O fluxo de recuperação é o caminho mais curto para ATO. Ele quebra quando o
> atacante **desvia o token** (array de e-mails), **reusa a sessão/JWT** da
> vítima, ou recebe o link em canal inseguro.

## Quando usar

- "Esqueci a senha", "reenviar verificação", "trocar senha", "recuperar conta".
- Você vê `email`, `reset_token`, `otp`, `jwt`, `session` no fluxo.
- A resposta do reset inclui token/link ou um JWT.

## 1. Array de e-mails (token vai para o atacante)

Upserve #322985: enviar um **array** de e-mails em vez de um único fez o reset
para `admin@alvo.com` ser entregue também a `attacker@evil.com`.

```http
POST /api/v1/password_reset
{"email": ["admin@alvo.com", "attacker@evil.com"]}
```

GitLab #2293343: `{"user":{"email":["vitima@gmail.com","attacker@gmail.com"]}}`
→ o reset link final chegou ao atacante → **0-click ATO** só com o e-mail da
vítima.

Teste: troque `"email":"x"` por `["x","seu"]` em todo endpoint de reset/convite.

## 2. Reuso de sessão/JWT da vítima (0-click)

Remitly #2831902: capturava-se o `JWT` e o `AMP_*` (deviceId/userId/sessionId) da
**vítima** em `/orchestrator/v1/password_reset/start`, e substituía-se no request
do atacante → reset sem interação da vítima.

Padrão: o reset confia em `session`/`JWT` do corpo em vez de derivar da sessão
autenticada. Troque o token/sessão pelo da vítima.

## 3. Link em HTTP / canal inseguro

Mattermost #1888915: link de reset enviado por **HTTP** (não HTTPS) → interceptável.
Verifique o esquema do link e se ele é reutilizável.

## 4. Token fraco / previsível / reutilizável

- Token numérico curto (brute force) — ver `hunt-brute-force`.
- Token não invalidado após uso (replay).
- Token sem binding (funciona de outro IP/browser).
- Token em resposta JSON (ver `access-email-verification-e-sso`).

## 5. Reset para conta de outro (troca de identificador)

Se o reset aceita `user_id`/`account_id` no corpo, troque pelo da vítima
mantendo sua sessão (ver `idor-account-takeover`).

## 6. Confirmar o ATO

| Prova | Como |
|---|---|
| token/link recebido | caixa do atacante com o link de reset de B |
| senha alterada | login com a nova senha na conta de B |
| 0-click | reset aplicado sem ação da vítima |

A prova final é **logar na conta de B** com a senha nova.

## Evidência mínima (`record_finding`)

- `endpoint` do reset + o payload (array/JWT/sessão).
- `evidence`: o e-mail/link recebido no seu controle **e** o login na conta de B.
- `control_evidence`: o reset normal enviando o link para a caixa da vítima.
- `chain`: reset → nova senha → login.

## Cobertura (`record_coverage`)

- `array` — array de e-mails aceito?
- `sessao/jwt` — token da vítima aceito no request?
- `http` — link em HTTP?
- `token-fraco` — previsível/reutilizável?
- `ato` — login na conta de B confirmado?

## Falsos positivos e kill signals

- Reset exige **confirmação na caixa da vítima** e você não a recebe.
- Array rejeitado (validação de tipo).
- Token expira/só funciona uma vez e você não o tem.
- Link HTTP mas com HSTS/redirect imediato e token de uso único.
- `user_id` do corpo ignorado (backend usa sessão).

## Orçamento e parada

- Teste o array primeiro (barato e frequente); depois sessão/JWT.
- Use e-mail de B **seu** como "vítima" para provar sem tocar terceiros.
- Sem login na conta de B, registre o primitivo (token leak) e a limitação.
