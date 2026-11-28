---
title: IDOR — Bypass de controles e falsos positivos
tags: [idor, bypass, method-swap, version-rollback, header, param-pollution, encoding, 403, falso-positivo]
upstream: hexbrainai.com (HackerOne #3560256 GitHub, #2381816 Tools for Humanity, #2633771 HackerOne), core-security-arsenal.md (IDOR/Auth Bypass)
---

# IDOR — bypass de controles e falsos positivos

> Quando um endpoint bloqueia (403/404/redirect), o IDOR pode ainda existir por
> **outra porta**: outro verbo, outra versão, outro header, outro encoding. E
> quando parece que "funciona", boa parte é falso positivo — esta skill separa os
> dois casos.

## Quando usar

- O `GET` com ID trocado dá `403`, mas você suspeita que o objeto é acessível por
  outra rota.
- O endpoint tem versões (`/v1/`, `/v2/`), verbos alternativos, ou aceita headers
  de contexto (`X-Org-ID`, `X-User-ID`).
- Você precisa decidir se um `200` é IDOR real ou ruído.

## 1. Method swap (outro verbo, outro controle)

Controles são frequentemente aplicados por rota+verbo, não por objeto:

```http
GET    /api/users/ID_B   -> 403
PATCH  /api/users/ID_B   -> 200   # checagem esquecida no PATCH
PUT    /api/users/ID_B   -> 200
DELETE /api/users/ID_B   -> 200
POST   /api/users/ID_B   -> 200
```

Sempre rode a matriz de verbos (`core-bug-bounty.md` → Variants). Exemplo
Rocket.Chat #2028450: a UI esconde "delete" após sair do canal, mas
`POST /api/v1/method.call/deleteMessage` aceita o `id`.

## 2. Version rollback

Uma versão antiga costuma esquecer a checagem adicionada na nova:

```http
GET /api/v2/orders/ID_B   -> 403
GET /api/v1/orders/ID_B   -> 200   # sem checagem de dono
```

Teste `/v1/`, `/v2/`, `/internal/`, `/legacy/`, `/beta/` para o mesmo recurso
(ver `hunt-shadow-api` no repositório principal).

## 3. Header/context injection

Alguns apps derivam o "dono" de headers que o cliente controla:

```http
X-User-ID: ID_DA_VITIMA
X-Org-ID: ORG_DA_VITIMA
X-Tenant-ID: TENANT_B
X-Forwarded-User: victim
```

Se o backend confia no header em vez da sessão, você "vira" a vítima. Também teste
`X-HTTP-Method-Override: PUT/DELETE` quando o método real é bloqueado.

## 4. Parameter pollution / duplicação

```http
GET /api/orders?id=SEU_ID&id=ID_DA_VITIMA
GET /api/orders?id=SEU_ID,ID_DA_VITIMA
GET /api/orders?user_id=ID_DA_VITIMA   # parâmetro extra que o backend lê
```

Quando há WAF/validação no primeiro valor, o backend pode usar o segundo.

## 5. Encoding e normalização de ID

- Base64: decodifique, troque o ID, reencodifique (padding igual).
- Unicode/fullwidth, case (`/Users/` vs `/users/`), trailing slash, `..;`,
  dupla-codificação (`%252f`).
- GID/URN: troque só o número, mantenha o tipo.
- Número como string (`"123"` vs `123`), float (`123.0`), hex.

Diferenças de parser entre WAF e app são o ponto (ver `waf-bypass`).

## 6. Path × corpo descasado

A autorização valida **um** identificador e a ação usa **outro**:

```http
POST /api/orgs/ORG_A/reviewers     # valida ORG_A (seu)
{"owner_id": "ORG_B"}              # aplica em ORG_B (vítima)
```

GitHub #3560256 (CVE-2026-3307): autorização no repositório da URL, ação no
`owner_id` do corpo. Sempre divirja path e corpo e veja qual vence.

## 7. Falsos positivos (o que NÃO é IDOR)

| Sinal | Conclusão |
|---|---|
| `200` com o **seu** dado (backend ignora o ID) | não é IDOR |
| `200` com corpo vazio / `null` / `data:null` | não retornou objeto |
| `403`/`404`/redirect para login | há checagem |
| Objeto **público por design** (perfil, post, asset) | não é IDOR |
| Diferença só de timestamp/ordenação (diff ruidoso) | normalize antes |
| Você usou a sessão do **dono** para ler o objeto | comportamento normal |
| ID "cosmético" (troca mas usa sessão) | não é IDOR |
| Introspection/erro de GraphQL sem objeto | não é IDOR |

## 8. Confirmar bypass de verdade

Para afirmar que o bypass funcionou, exija a **mesma prova de IDOR**: dado único
de B no corpo, ou efeito em B. Um `200` após bypass não basta se o corpo não
mostra o objeto da vítima.

## Evidência mínima (`record_finding`)

- `bypass`: qual porta funcionou (verbo/versão/header/encoding/descasamento).
- `evidence`: a requisição de bypass + resposta com o dado/efeito de B.
- `control_evidence`: a rota "protegida" retornando 403 (mostra que o bypass é o
  que abriu), e a mesma chamada com o seu ID.
- `reproduction`: a requisição exata, incluindo headers e encoding.

## Cobertura (`record_coverage`)

- `method-swap` — algum verbo alternativo passa?
- `version` — versão antiga sem checagem?
- `header` — `X-User-ID`/`X-Org-ID` aceitos?
- `pollution` — parâmetro duplicado/extra lido?
- `encoding` — variante de ID contorna validação?
- `path-body` — descasamento path×corpo?

## Falsos positivos e kill signals

- Bypass retorna `200` mas o corpo é o seu dado ou vazio → sem IDOR.
- Header aceito mas **sobrescrito** pela sessão no backend → sem efeito.
- Versão antiga retorna o objeto, mas é **público** naquela versão.
- Diferença de resposta causada por cache/CDN, não por autorização.
- `200` de erro genérico (página HTML de "ok") sem o objeto.

## Orçamento e parada

- Rode a matriz de verbos/versões uma vez por objeto; não repita 20 combinações.
- Se todas as portas dão 403/404 com corpo vazio, registre `protegido` e pare.
- Só escale o bypass para "achado" quando houver dado de B comprovado.
