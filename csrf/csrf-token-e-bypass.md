---
title: CSRF — Tokens: falhas de validação e bypass
tags: [csrf, token, csrf-token, double-submit, session-binding, replay, null-byte, path-traversal]
upstream: hexbrainai.com class=CSRF (HackerOne #1483327, #1727221, #2513333, #301862, #2041007, #415238, #994504)
---

# CSRF — tokens: falhas de validação e bypass

> O token só protege se for **imprevisível, único por sessão/usuário, validado
> no servidor e obrigatório**. A maioria dos bypasses explora um desses elos:
> token não checado, token reaproveitável, token de outra sessão, ou token
> "vazado".

## Quando usar

- Existe `csrf_token`/`authenticity_token`/`X-CSRF-Token` e você quer contornar.
- O token parece estático, curto, ou igual entre sessões/usuários.
- O endpoint aceita a request **sem** o header/param em alguma variante.

## 1. Remover o token (o teste mais barato)

```bash
# sem o parâmetro
curl -s -o /dev/null -w '%{http_code}\n' -b "$COOKIE" -X POST \
  -d 'email=attacker@evil.test' https://ALVO/account/email
# sem o header
curl -s -o /dev/null -w '%{http_code}\n' -b "$COOKIE" -X POST \
  -H 'Content-Type: application/json' -d '{"email":"attacker@evil.test"}' \
  https://ALVO/account/email
```

Caso #2041007 (ownCloud): requisições sem o header de token **não** lançavam
`CrossSiteRequestForgeryException` (bug: `getHeader("Authorization")` era `""` e
não `null`). Se 200/302 com efeito → CSRF.

## 2. Token não vinculado à sessão/usuário

Caso #2513333 (Mozilla): `csrftoken` **não único** por sessão; `csrfmiddlewaretoken`
podia ser alterado. Teste com **duas** contas:

```
token da conta A  → usar no request da conta B
token de sessão antiga → usar após re-login
token de outra aba/anônimo → usar autenticado
```

Se a ação executa, o token é "global" → CSRF (qualquer um obtém um token válido
da própria conta).

## 3. Token não verificado em algum caminho

- **Método alternativo**: a UI usa POST; teste GET/PUT/PATCH (ver
  `csrf-json-e-api` e #415238 admin runner via GET).
- **Endpoint irmão**: `/api/v1/action` valida, `/api/v2/action` não.
- **Formatos**: JSON valida, form-encoded não (e vice-versa).
- **Caso #994504** (Shopify): `authenticity_token` **não verificado** → mudar
  nome do negócio.
- **Caso #1483327** (Stripe): sistema de validação de token **desabilitado** no
  dashboard (ver skill de detecção).

## 4. Replay e uso único

Se o token é de uso único e você o reutiliza com sucesso → falha de validação:

```
1. capture token
2. execute a ação
3. execute de novo com o MESMO token → se aceita, é reaproveitável
```

Token reaproveitável + ausência de binding = bypass prático quando você obtém
**um** token (via XSS/cache/leak).

## 5. Token vazado (a ponte para o CSRF)

Um token só ajuda se você conseguir **um válido para a vítima**:

- **Páginas sem `no-cache`** → token cacheado por CDN (Web Cache Deception) —
  ver `csrf-cache-e-encadeamento` (#260697).
- **Token na URL/GET** → aparece em logs/Referer/histórico.
- **Token em HTML público/erro 404** (Discourse expõe o `<meta name="csrf-token">` até em 404).
- **Cookie injection** para forjar `csrftoken` — ver `csrf-samesite-e-cookies`
  (#26647, Django via Google Analytics).

## 6. Path traversal e "limited CSRF"

Caso #301862: `invitation_token=/../../test` fez o servidor buscar
`/test.json` — um CSRF "limitado" via GET. Teste parâmetros que viram caminho:

```
?invitation_token=/../../action
?return_to=..%2f..%2faction
```

## 7. Null byte / manipulação do token de estado

Caso #1046630 (Streamlabs OAuth): `%00` no `state` contornou a validação
(ver `csrf-oauth-e-sso`). Teste `%00`, truncamento, case, duplicação do param.

## Evidência mínima (`record_finding`)

- `evidence`: request **sem** token (ou com token de outra conta) que produziu
  efeito, com a resposta e o estado alterado.
- `control_evidence`: request **com** token válido (aceita) e **sem** cookie
  (rejeita), provando que a falha é a validação do token.
- `confidence`: `high` com efeito observado; `medium` se só o status 200 sem
  confirmação do estado.

## Cobertura (`record_coverage`)

- `remocao` — request sem token aceita?
- `binding` — token de outra conta/sessão aceita?
- `caminho` — método/versão/formato sem validação?
- `replay` — token reutilizável?
- `vazamento` — token acessível (cache/URL/404)?

## Falsos positivos e kill signals

- Request sem token retorna 403/419/422 consistente → validação correta.
- Token de outra conta rejeitado (session-bound) → sem bypass.
- 200 sem efeito (página de erro renderizada com status 200) → confirme o estado.
- Token "previsível" mas validado por sessão → não é bypass prático sozinho.
- `csrfmiddlewaretoken` refletido mas request falha na checagem → sem achado.

## Orçamento e parada

- Comece removendo o token (1 request); é o teste que mais rende.
- Depois teste binding com **duas** contas (2 requests).
- Se o token é forte, session-bound e obrigatório em todos os caminhos, registre
  e vá para SameSite/Origin.
