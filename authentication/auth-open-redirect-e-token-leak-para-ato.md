---
title: Auth — Open redirect e vazamento de token para ATO
tags: [auth, open-redirect, token-leak, referer, returnUrl, state, oauth, ato, xssi]
upstream: hexbrainai.com (HackerOne #206591 Uber central, #905607 CS Money, #1544236 Insightly, #173551 Uber token, #739737 PayPal XSSI, #1632973 32red proxy)
---

# Auth — open redirect e vazamento de token para ATO

> Open redirect sozinho é Low. Ele vira **ATO** quando o fluxo de auth carrega
> **token/code** numa URL que pode ser redirecionada para o atacante, ou quando o
> token vaza por Referer/XSSI.

## Quando usar

- Parâmetros `returnUrl`, `next`, `redirect`, `continue`, `state`, `callback`.
- Fluxos de login/OAuth que retornam a uma URL controlável.
- Token/code na URL (fragment/query) + página que carrega recursos externos.

## 1. Open redirect no fluxo de auth

- Uber #206591: open redirect em `central.uber.com` → ATO (o fluxo de auth
  retornava a URL do atacante com a credencial).
- CS Money #905607: open redirect → ATO.
- Insightly #1544236: `returnUrl` redirecionava para phishing → captura de
  credenciais.

```http
GET /login?returnUrl=https://atacante.com HTTP/1.1
# após login, o servidor redireciona (com token/cookie?) para atacante.com
```

Teste: `returnUrl`/`next` com host externo, `//atacante.com`,
`https://alvo.com@atacante.com`, path traversal, subdomínio tomado.

## 2. Token no Referer / XSSI

Uber #173551: token de reset vazava (Referer). PayPal #739737: tokens do
security challenge vazavam via **XSSI** (JSON em JS) para terceiros → replay da
autenticação → senha exposta.

Sinal: token/code em `#fragment` **não** vaza em Referer (bom); token em `?query`
em página que carrega imagem/script externo **vaza**. Teste com `Referrer-Policy`.

## 3. Proxy reverso mal configurado

32red #1632973: proxy reverso mal configurado → 1-click ATO. Sinal: um proxy/edge
que encaminha credenciais para destino controlável.

## 4. Confirmar a cadeia

| Elo | Prova |
|---|---|
| open redirect | `Location:` para o seu host |
| token no redirect | `code`/token chega ao seu host |
| token no Referer | requisição ao seu servidor com `Referer` contendo token |
| troca | `code`/token de B vira sessão de B |

## Evidência mínima (`record_finding`)

- `fluxo` + parâmetro de redirect + a URL de destino.
- `evidence`: `Location:`/Referer/request ao seu host **com** o token/code de B;
  e `GET /me` = B após trocar.
- `control_evidence`: `returnUrl` legítimo rejeitando host externo; e
  `Referrer-Policy: no-referrer` num fluxo protegido.
- `impact`: conta de B.

## Cobertura (`record_coverage`)

- `open-redirect` — host externo aceito?
- `token-redirect` — token/code no redirect?
- `referer` — token vaza por Referer?
- `xssi` — token em JS/JSON?
- `ato` — B confirmado?

## Falsos positivos e kill signals

- `returnUrl` com allowlist **exata** (rejeita host externo).
- Token em `#fragment` (não vai em Referer) e `Referrer-Policy` restritiva.
- `code` de uso único e vinculado ao `client`.
- Redirect só para paths relativos.
- Open redirect sem credencial no fluxo → Low (não é ATO).

## Orçamento e parada

- Open redirect isolado é Low; só escale se houver token/code no fluxo.
- A prova é o token de B no seu host + sessão de B; sem isso, registre o primitivo.
- Use conta controlada; não capture token real.
