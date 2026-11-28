---
title: Access Control — OAuth, SSO e troca de código/token
tags: [access, oauth, sso, redirect-uri, authorization-code, state, pkce, postmessage, idp, token-theft]
upstream: hexbrainai.com (HackerOne #1861974 pixiv, #821896 PlayStation, #740989 Shopify Stocky, #1567186 Reddit Apple, #270981 Shopify partner, #617896 GitLab)
---

# Access Control — OAuth, SSO e troca de código/token

> OAuth/SSO move a confiança de senha para **tokens e redirects**. Falhas:
> `redirect_uri` manipulável (roubo de código), token trocado no momento errado
> (Stocky), e-mail do IdP não verificado (GitLab), `postMessage`/Referer vazando
> token. A prova é a conta de B acessível com o código/token roubado.

## Quando usar

- O alvo tem "Login com X" (Google/Apple/Salesforce/Okta), OAuth próprio,
  `redirect_uri`, `response_type`, `state`, `code`, `access_token`.
- Há SSO empresarial (SAML/OIDC) com provisionamento.
- Apps de terceiros/partners integrando via OAuth.

## 1. `redirect_uri` manipulável (roubo de código)

pixiv #1861974: `redirect_uri` aceitava path traversal
(`/callback/../../../../ja/items/[produto]`) → o `code` caía numa página do
atacante (via Google Analytics) → **roubo de authorization code**.

```
redirect_uri=https://alvo.com/callback/../../../../ja/items/ATACANTE
redirect_uri=https://alvo.com@atacante.com/callback
redirect_uri=https://alvo.com.atacante.com/callback
redirect_uri=https://atacante.com/callback?x=alvo.com
```

Teste: `@`, sufixo/prefixo, path traversal, subdomínio tomado (ver
`misconfig-subdomain-takeover`), esquema (`http`), fragmento.

## 2. Troca de token no momento errado (Stocky)

Shopify #740989: o OAuth do Stocky concedia acesso **no início** do fluxo (não no
fim) → staff **sem** permissão de Apps acessava o Stocky (auth bypass).

Padrão: o app confia na existência da sessão OAuth antes de completar o
consent/validação. Teste interromper o fluxo no meio e ver se já há acesso.

## 3. E-mail do IdP sem verificação

GitLab #617896: Salesforce permitia e-mail arbitrário → signup com qualquer
domínio, bypass de allowlist. Ver `access-email-verification-e-sso`.

## 4. `response_type`/`state`/`PKCE`

- `response_type=token` (implicit) vaza token no fragment → Referer/postMessage.
- `state` ausente/estático → CSRF de OAuth (link de conta).
- Sem PKCE em cliente público → code interception.

## 5. Token via `postMessage`/Referer

PlayStation #821896: token no `postMessage` sem `targetOrigin` → roubo. Reddit
#1567186: `response_type` switch + link XSS → account hijack com Apple sign-in.
Ver `misconfig-postmessage-e-token-leak`.

## 6. Confirmar o ATO

| Prova | Como |
|---|---|
| código roubado trocado por token | `POST /token` com o code de B |
| token usado | `GET /me` retorna B |
| bypass de consent | acesso antes do fim do fluxo |

## Evidência mínima (`record_finding`)

- `fluxo` OAuth + o parâmetro manipulado (`redirect_uri`, `response_type`,
  `state`).
- `evidence`: o `code`/token de B chegando ao seu controle **e** `GET /me`
  retornando B.
- `control_evidence`: `redirect_uri` legítimo rejeitando o host do atacante.
- `chain`: redirect → code → token → conta de B.

## Cobertura (`record_coverage`)

- `redirect-uri` — bypass testado (`@`/sufixo/traversal)?
- `momento` — acesso antes do fim do consent?
- `idp-email` — e-mail do IdP verificado?
- `state/pkce` — CSRF/interception?
- `postmessage` — token vazado?

## Falsos positivos e kill signals

- `redirect_uri` com allowlist **exata** (rejeita o host do atacante).
- `code` de uso único e vinculado ao `client`/PKCE.
- Token expira rápido e não é reutilizável.
- E-mail do IdP marcado `email_verified`.
- Consent obrigatório antes de qualquer acesso.

## Orçamento e parada

- Teste `redirect_uri` primeiro (mais direto); depois momento/consent.
- A prova é o `code`/token de B no seu controle + `GET /me` = B.
- Use app/conta de teste; não roube token real de terceiro.
