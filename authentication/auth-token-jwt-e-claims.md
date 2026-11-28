---
title: Auth — Token, JWT e validação de claims
tags: [auth, jwt, token, audience, exp, assinatura, hardcoded-secret, client-side-mint, ato]
upstream: hexbrainai.com (HackerOne #1889161 Argo CD aud, #638635 Trint Zendesk JWT, #3994056 R3 JFrog join.key, #1087489 Shopify GH token, #1103582 HackerOne Jira JWT)
---

# Auth — token, JWT e validação de claims

> JWT/token é a credencial. Falhas de validação (`aud`, `exp`, assinatura),
> geração no cliente, ou segredo hardcoded permitem **forjar** um token para
> qualquer identidade. A prova é o recurso de B acessível com o token forjado.

## Quando usar

- App usa JWT/Bearer/OIDC/SSO tokens.
- Você vê `eyJ...` (JWT), `Authorization: Bearer`, `id_token`, `access_token`.
- Integrações que geram JWT (Zendesk SSO, Argo CD, JFrog).

## 1. Claim `aud` (audience) não validada

Argo CD #1889161: o servidor validava a assinatura mas **não o `aud`**, então
aceitava tokens destinados a **outros** serviços do mesmo IdP → privilégios de B.

```bash
# pegue um token válido para outro audience (mesmo IdP) e use no alvo
curl -H "Authorization: Bearer $TOKEN_OUTRO_AUD" https://alvo/api/me
```

Teste: token emitido para outro serviço do mesmo IdP é aceito?

## 2. `exp`/claims mal validadas

Linktree (ver `access-token-jwt-e-sessao`): `exp` no passado aceito. Teste:
`exp` ausente, no passado, tipo string, `nbf`/`iat` no futuro.

## 3. Geração de JWT no cliente / segredo hardcoded

Trint #638635: `REACT_APP_ZENDESK_SECRET` no bundle JS → qualquer um **minte** um
JWT e impersona qualquer cliente no Zendesk.

```bash
# segredo achado no source map -> forja token
jwt.encode({"email":"vitima@x","iat":now,"jti":uuid}, SECRET, "HS256")
# use em /access/jwt?jwt=...
```

Sinal: `*_SECRET`, `JWT_SECRET`, `signing key` em JS/source map/.env. Ver
`auth-credenciais-expostas-e-hardcoded`.

## 4. Segredo default / chave vazia

R3 JFrog #3994056: `join.key` **default vazio** → forjar JWT de admin (292 contas,
repos). Teste segredos default (`""`, `secret`, `changeme`, nome do produto).

## 5. Token de serviço/integração vazado

Shopify #1087489: `GH_TOKEN` num app.asar → read/write em repos. HackerOne
#1103582: plugin Jira vazava JWT para usuários sem permissão. Ver
`auth-credenciais-expostas-e-hardcoded`.

## 6. Confirmar

| Falha | Prova |
|---|---|
| aud | token de outro serviço acessa recurso de B |
| exp | token expirado aceito |
| forja | token gerado por você = identidade de B |
| default key | token forjado = admin |

## Evidência mínima (`record_finding`)

- `token`/claim manipulada ou segredo usado.
- `evidence`: recurso de B (ou admin) acessível com o token forjado/aceito.
- `control_evidence`: token válido de B acessando o mesmo; e o token forjado
  rejeitado quando a validação funciona.
- `impact`: identidade/escopo alcançado.

## Cobertura (`record_coverage`)

- `aud` — validada?
- `exp` — validada?
- `client-mint` — segredo no cliente?
- `default-key` — chave default/vazia?
- `ato` — B/admin confirmado?

## Falsos positivos e kill signals

- `aud`/`exp`/assinatura validados (token de outro serviço rejeitado).
- Segredo forte, fora do bundle.
- Token forjado retorna 401.
- Chave default não usada em produção.
- Token vazado expira/escopo mínimo.

## Orçamento e parada

- Para forging, siga `hunt-jwt-crypto`; aqui prove o efeito (identidade).
- Teste `aud` com token de outro serviço do mesmo IdP (barato).
- Use conta controlada; não forje token de terceiro real.
