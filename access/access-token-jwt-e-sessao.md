---
title: Access Control — Token, JWT e sessão
tags: [access, token, jwt, sessao, expiracao, mfa, invalidation, bearer, api-key, scim]
upstream: hexbrainai.com (HackerOne #1760403 Linktree JWT, #667739 Grammarly MFA sessions, #1577940 HackerOne API key, #821896 PlayStation token, #1711938 GitHub Apps tokens, #2579939 GitHub SAML)
---

# Access Control — token, JWT e sessão

> Tokens são a credencial de acesso. Falhas de **validação** (JWT), **expiração**
> e **invalidação** (logout/revogação/MFA) permitem reuso e escalonamento. A prova
> é acessar a conta/recurso de B com um token que não deveria valer.

## Quando usar

- App usa JWT/Bearer/API key/refresh token.
- Fluxos de logout, "revogar sessão", ativar MFA, trocar senha, banir usuário.
- Tokens expostos (Referer, postMessage, log) — ver `misconfig-postmessage-e-token-leak`.

## 1. JWT: validação de assinatura e claims

Linktree #1760403: JWT era validado com **claim de expiração no passado** (bypass)
→ ATO. Padrão: backend não valida `exp`/`signature` corretamente.

Teste:

```bash
# alg:none / assinatura removida
# exp no passado, exp ausente, exp como string
# trocar sub/role sem re-assinar
```

Ver `hunt-jwt-crypto` para forging (alg:none, RS256→HS256). Aqui o foco é
**validação de claims/expiração** e reuso.

## 2. Sessão não invalidada

Grammarly #667739: sessões criadas **antes** da ativação do MFA continuavam
válidas depois → bypass do MFA. Shopify #273099: permissão revogada não
deslogava.

Teste:

1. abra sessão como A (antes da mudança);
2. ative MFA / troque senha / revogue permissão / bana A;
3. use a sessão antiga → se ainda funciona, é falha de invalidação.

```http
GET /api/me
Cookie: session=SESSAO_ANTIGA
```

## 3. API key após banimento/remoção

HackerOne #1577940: usuário **banido** ainda acessava a conta deletada via **API
key**. Padrão: banimento/remoção invalida a sessão web mas não as API keys.

Teste: bana/remove A, depois use a API key de A.

## 4. Token de app/escopo (GitHub Apps)

GitHub #1711938: `Scoped-User-To-Server` tokens de GitHub Apps obtinham acesso
**total** aos projetos do usuário no GraphQL v2 — o escopo do token não era
respeitado. Teste tokens de escopo mínimo e veja se acessam além.

## 5. SAML/SSO token e provisionamento

GitHub #2579939 (CVE-2024-6800): bypass de verificação de assinatura **SAML**
permitia logar como qualquer usuário. Ver
`access-provisioning-saml-e-tokens-de-app`.

## 6. Token vazado → reuso

PlayStation #821896: access token roubado (postMessage) → uso. Tokens de longa
duração sem revogação são o combustível de ATO (ver
`misconfig-postmessage-e-token-leak`).

## 7. Confirmar

| Prova | Como |
|---|---|
| JWT forjado/alterado aceito | `GET /me` retorna a identidade forjada |
| sessão antiga válida | ação pós-MFA/revogação com sessão prévia |
| API key pós-ban | acesso com a key de A banido |
| escopo ignorado | token mínimo acessa recurso amplo |

## Evidência mínima (`record_finding`)

- `token`/`sessão` + o que foi alterado (claim, momento, escopo).
- `evidence`: requisição com o token "inválido" retornando dado/ação de B.
- `control_evidence`: token válido de B retornando o mesmo; e o token rejeitado
  quando a validação funciona.
- `impact`: conta/recurso alcançado.

## Cobertura (`record_coverage`)

- `jwt` — assinatura/exp validadas?
- `sessao` — invalidação em MFA/logout/revogação?
- `api-key` — ban/remoção invalida?
- `escopo` — token de escopo mínimo respeitado?
- `reuso` — token vazado reutilizável?

## Falsos positivos e kill signals

- Token expirado/forjado retorna 401.
- Sessão antiga é invalidada após MFA/logout.
- API key do banido retorna 401.
- Escopo do token realmente limita o acesso.
- O token "vazado" expira em segundos e é de uso único.

## Orçamento e parada

- Teste invalidação (MFA/logout/revogação) antes de tentar forjar JWT.
- Para JWT, siga `hunt-jwt-crypto`; aqui prove o efeito (identidade alcançada).
- Use conta controlada; não reutilize token real de terceiro.
