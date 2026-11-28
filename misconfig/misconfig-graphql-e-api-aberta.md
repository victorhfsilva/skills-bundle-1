---
title: Misconfig — GraphQL introspecção e API sem autenticação
tags: [misconfig, graphql, introspection, api, unauthenticated, session, bola, waf-bypass]
upstream: hexbrainai.com (HackerOne #1132803 On-running, #4020767 Essity API aberta, #1258871 Shopify Cortex)
---

# Misconfig — GraphQL introspecção e API sem autenticação

> Duas falhas de configuração de API: (1) introspecção exposta revelando o schema;
> (2) rotas de dados **sem autenticação** alguma. A segunda é Critical quando lê
> ou escreve dados de usuários.

## Quando usar

- O alvo expõe `/graphql`, `/api`, `gql.*`, versões de API.
- Você quer enumerar operações, mutations e campos sensíveis.
- Uma API responde dados sem `Authorization`/cookie.

## 1. Introspecção (recon, não achado sozinho)

On-running #1132803: introspecção aberta em `/en-in/graphql` revelou queries,
mutations e `userExists(email)` → enumeração de usuários.

```bash
curl -s https://ALVO/graphql -H 'Content-Type: application/json' \
 -d '{"query":"{__schema{types{name fields{name args{name}}}}}"}' | jq .
```

O que fazer com o schema:

- liste **mutations** (escrita) e queries com `id`/`email`/`userId`;
- procure campos sensíveis (PII, tokens, billing);
- teste cada operação com IDs de outro usuário (IDOR — ver `idor-graphql-e-node`).

> Introspecção sozinha é **informativo** (`core-triage-validation`). O achado é
> o resolver retornando dado de outro dono ou a rota sem auth.

## 2. API sem autenticação (o achado forte)

Essity #4020767: sete rotas, só a de entrada do Teams autenticada; todas as rotas
de dados abertas:

| Rota | Método | Auth |
|---|---|---|
| `/api/sessions` | GET | nenhuma |
| `/api/sessions/{id}/history` | GET | nenhuma |
| `/api/sessions/{id}` | DELETE | nenhuma |
| `/api/chat` | POST | só WAF (bypassável) |
| `/api/feedback` | POST | nenhuma |
| `/api/health` | GET | nenhuma |

Impacto: ler, escrever e apagar **histórico de conversa de qualquer usuário**.

Teste:

```bash
# sem cookie/Authorization
curl -s https://ALVO/api/sessions | jq .
curl -s https://ALVO/api/sessions/ID_DA_VITIMA/history | jq .
```

Se retorna dados de outro usuário sem credencial → Critical.

## 3. Bypass de WAF na rota "protegida"

Essity: `/api/chat` bloqueado por regra de WAF, mas `Content-Type: text/plain` (em
vez de `application/json`) passou. Sempre teste variações de content-type,
método e encoding quando há WAF (ver `waf-bypass`).

## 4. Mapear a superfície de API

```bash
# versões e rotas
for p in /api /api/v1 /api/v2 /graphql /api/graphql /rest /v1; do
  curl -s -o /dev/null -w "%{http_code} $p\n" https://ALVO$p
done
# schema/OpenAPI expostos
curl -s https://ALVO/swagger.json https://ALVO/openapi.json https://ALVO/api-docs
```

APIs "internas" publicadas sem auth são comuns (Cortex #1258871: `/config`,
`/debug/pprof`).

## 5. Provar impacto

| Prova | Severidade |
|---|---|
| Lê dado de outro usuário sem auth | Critical |
| Escreve/apaga dado de outro usuário | Critical |
| Introspecção + enumeração de usuários | Low/Medium |
| Introspecção sozinha | Informativo |
| Rota só com health/config | Low |

## Evidência mínima (`record_finding`)

- `endpoint` + método + **ausência** de credencial (mostre o header vazio).
- `evidence`: resposta com dado de outro usuário (sessão/histórico/PII).
- `control_evidence`: a mesma rota **com** auth de outro usuário retornando o
  mesmo dado (prova que é de B), e a rota de entrada do app exigindo auth.
- `impact`: leitura/escrita/exclusão.

## Cobertura (`record_coverage`)

- `introspeccao` — aberta/fechada?
- `auth` — rota sem auth?
- `dado` — de outro usuário?
- `waf` — bypass necessário (content-type)?
- `mutations` — escrita alcançável?

## Falsos positivos e kill signals

- Introspecção aberta sem exploração → informativo.
- Rota sem auth que só retorna `health`/versão → baixo.
- `/api/sessions` retorna **suas** sessões (auth por cookie que você enviou).
- 401/403 sem credencial → protegida.
- Dados "de outro" são públicos/demonstração.

## Orçamento e parada

- Introspecção é recon; gaste esforço na rota que retorna dado.
- Prove com um objeto controlado de B; não dumpe a base.
- Se a rota exige auth, registre e passe para IDOR/BOLA.
