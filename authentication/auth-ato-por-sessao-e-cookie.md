---
title: Auth — ATO por sessão e cookie
tags: [auth, sessao, cookie, ato, session-fixation, expiracao, invalidacao, logout, replay]
upstream: hexbrainai.com (HackerOne #745324 HackerOne cookie, #1162443 Shopify no-expiry, #423136 Shopify session fixation, #837729 Shopify session after logout, #1380121 Urban Company weak signing)
---

# Auth — ATO por sessão e cookie

> A sessão é a credencial pós-login. Quando ela **vaza**, **não expira**, **não é
> invalidada** ou é **fixável**, o atacante entra sem senha. A prova é usar a
> sessão e ver `GET /me` = B.

## Quando usar

- Cookie de sessão aparece em resposta, URL, log, Referer, screenshot, report.
- Fluxos de logout, "revogar sessão", troca de senha, ativar MFA.
- OAuth callback que **não regenera** o cookie de sessão.
- Sessão assinada com segredo fraco/padrão.

## 1. Cookie vazado → reuso

HackerOne #745324: um cookie de sessão de analista vazou num report; quem o usou
acessou a conta. Um cookie válido **é** a conta.

```http
GET /api/me HTTP/1.1
Cookie: session=COOKIE_DE_B
```

Se retorna B → ATO. Cookies de longa duração sem binding de IP/dispositivo são o
combustível.

## 2. Sessão sem expiração / sem invalidação

- Shopify #1162443: sem expiração após logout; cookie antigo reusável.
- Shopify #837729: sessão continuava válida após logout; senha da loja exibida.

Teste: faça logout → reuse o cookie. Depois troque a senha → reuse a sessão
antiga. Se ainda funciona, é falha de invalidação.

## 3. Session fixation

Shopify #423136: apps não geravam **novo** cookie de sessão no callback OAuth; um
`_flow_session` fixado pelo atacante autenticava como a vítima.

```http
# atacante obtém/define o ID de sessão antes do login da vítima
Cookie: _flow_session=EVIL; domain=.shopifycloud.com; path=/
```

Teste: fixe o ID de sessão, faça a vítima logar, use o **mesmo** ID → se
autentica como vítima, é fixation.

## 4. Sessão assinada com segredo fraco/padrão

Urban Company #1380121: `REDASH_COOKIE_SECRET` fraco permitia **forjar** cookie de
sessão e link de reset para `user_id=1`.

```python
from itsdangerous import URLSafeTimedSerializer
serializer = URLSafeTimedSerializer("SEGREDO_FRACO")
serializer.dumps(str("1"))   # cookie/reset forjado
```

Sinal: cookie tipo Flask/itsdangerous, JWT HS256 com segredo default, `session`
base64 com assinatura previsível. Teste segredos comuns (`secret`, `changeme`,
nome do app).

## 5. Binding de sessão (o que mitiga)

- Sessão presa a IP/dispositivo (HackerOne adicionou IP restriction após #745324).
- Rotação de ID no login e no OAuth callback.
- Invalidação em logout/troca de senha/MFA.
- Expiração absoluta e por inatividade.

## 6. Confirmar o ATO

| Prova | Como |
|---|---|
| cookie reusado | `GET /me` = B após logout de B |
| fixation | ID fixado autentica como B |
| forja | cookie assinado por você vira sessão de B |
| expiração | sessão antiga ainda válida dias depois |

## Evidência mínima (`record_finding`)

- `fluxo` (vazamento/fixation/forja) + o cookie/segredo usado.
- `evidence`: `GET /me` (ou dashboard) retornando B com a sessão obtida.
- `control_evidence`: a mesma requisição sem o cookie (401) e o login legítimo de
  B.
- `impact`: conta de B acessível.

## Cobertura (`record_coverage`)

- `vazamento` — cookie exposto?
- `expiracao` — sessão pós-logout válida?
- `fixation` — ID fixado autentica?
- `forja` — segredo fraco/padrão?
- `ato` — B confirmado?

## Falsos positivos e kill signals

- Cookie expirado/revogado retorna 401.
- Sessão presa a IP/dispositivo diferente → rejeitada.
- Novo ID gerado no login (sem fixation).
- Segredo forte/aleatório (forja inviável).
- Cookie é de **B** que você já controla (não é vazamento).

## Orçamento e parada

- Teste invalidação (logout/troca) e fixation antes de tentar forjar segredo.
- A prova é a sessão de B; sem ela, registre o primitivo.
- Use B controlada; nunca reuse cookie real de terceiro.
