---
title: IDOR em GraphQL — node(), GID, mutations e batch
tags: [idor, graphql, node, gid, mutation, batch, cross-tenant, field-level]
upstream: hexbrainai.com (HackerOne #2122671 HackerOne, #2207248 Shopify, #984965 TikTok, #2968039 Autodesk, #2528293 GitLab, #980511 Shopify, #2381816 Tools for Humanity, #2633771 HackerOne)
---

# IDOR em GraphQL — node(), GID, mutations e batch

> GraphQL troca "path com ID" por "argumento com ID". A falha é a mesma: o
> resolver busca o objeto pelo ID enviado **sem** checar se pertence ao chamador.
> O alvo favorito é `node(id:)` e qualquer mutation que aceite um ID de objeto.

## Quando usar

- O alvo expõe `/graphql`, `gql.*`, `api/graphql`, Apollo/Relay.
- Você vê `gid://…`, `urn:…`, `base64("Type:ID")` ou IDs em `edges[].node.id`.
- Há mutations de "update/delete/add" que recebem IDs de objetos.

## 1. Mapear o schema (introspection ou observação)

Se a introspecção estiver aberta, liste queries/mutations e argumentos:

```graphql
{ __schema { types { name fields { name args { name type { name kind ofType { name } } } } } } }
```

Se estiver fechada, mapeie pelo **tráfego**: cada operação que você faz gera um
`operationName`; anote quais recebem `id`, `ids`, `input.id`, `ownerId`, `shopId`,
`tagId`, `draftOrderId`, `projectId`, `migrationId`.

> Introspecção sozinha **não é achado** (`core-triage-validation`). O achado é o
> resolver retornando o objeto de outro dono.

## 2. `node(id:)` — o vetor clássico

Relay expõe `node(id: ID!)` que resolve **qualquer** tipo pelo GID:

```graphql
{ node(id: "gid://shopify/BillingInvoice/1001") { ... on BillingInvoice { email address } } }
```

Procedimento:

1. Pegue o GID do seu próprio objeto e decodifique a estrutura (`Tipo/ID`).
2. Troque o número pelo ID da vítima (incremental → vizinho; UUID → colha).
3. Peça campos sensíveis via fragmento inline (`... on Tipo { campo }`).

Caso real (Shopify #2207248): `BillingInvoice` numérico e incremental em
`BillingDocumentDownload` e `BillDetails` → dump de PII de todas as lojas.

## 3. Mutations com ID de objeto (escrita)

Mutations são o lado destrutivo. Exemplos do corpus:

- HackerOne #2122671: `CreateOrUpdateHackerCertification` com ID de outro usuário
  → apaga licenças/certificações alheias.
- Autodesk #2968039: `deleteProfileImages` com `id` de outro usuário → apaga foto.
- Shopify #980511: `emailSenderConfigurationUpdate` — staff sem permissão altera
  e-mail de cliente de outra loja.
- TikTok #984965: `AddRulesToPixelEvents` — cross-tenant: adiciona/edita/apaga
  regras de pixel de outros anunciantes.

Padrão de teste: capture a mutation com **seu** ID, troque pelo ID de B, mantenha
a sessão de A, observe o efeito em B.

## 4. Cross-tenant por `ownerId`/`shopId` no input

Muitas mutations recebem um ID de "dono" separado do objeto:

```graphql
mutation { updateThing(input: { id: "OBJ_DE_B", ownerId: "ORG_DE_A" }) { ... } }
```

Se o resolver valida o `ownerId` mas **não** o vínculo `id ↔ ownerId`, você opera
no objeto de B "como se fosse" da sua org. Ver `idor-cross-tenant-e-admin`.

## 5. Batch e aliases (prova em uma requisição)

GraphQL permite pedir vários objetos numa chamada, útil para provar múltiplos
donos sem varredura agressiva:

```graphql
{
  a: node(id: "gid://app/Order/1001") { ... on Order { email } }
  b: node(id: "gid://app/Order/1002") { ... on Order { email } }
  c: node(id: "gid://app/Order/1003") { ... on Order { email } }
}
```

Se `a/b/c` trazem e-mails de **donos diferentes** com a sua sessão, é IDOR em
massa comprovado numa única evidência.

## 6. Field-level authorization

Mesmo quando o objeto é seu, alguns **campos** podem ser de outro escopo (ex.:
dados de cobrança, PII de membros). Peça o campo explicitamente; se o servidor
retorna o valor de outro usuário no mesmo objeto, é falha de autorização em
nível de campo (`core-security-arsenal` → GraphQL).

## Evidência mínima (`record_finding`)

- `endpoint` `/graphql` + `operationName` + a query/mutation **literal**.
- `evidence`: resposta com o dado único de B (e-mail, endereço, ID do dono).
- `control_evidence`: mesma query com o seu GID (retorna seu dado) e com o GID de
  B usando a sessão de B (comportamento normal).
- Para mutation: captura do objeto de B **antes/depois** (feita como B).

## Cobertura (`record_coverage`)

- `introspeccao` — aberta/fechada (e como mapeou).
- `node` — `node(id:)` retorna objeto de outro dono?
- `mutations` — quais mutations aceitam ID e afetam B?
- `cross-tenant` — `ownerId`/`shopId` validados contra o `id`?
- `batch` — múltiplos IDs numa requisição retornam donos distintos?
- `field-level` — campos sensíveis expostos no objeto?

## Falsos positivos e kill signals

- Resposta `{"data": null, "errors": [...]}` → o resolver recusou; não é IDOR.
- O "outro" objeto é público por design (perfil público, post aberto).
- `node()` retorna só o tipo/id, sem campo sensível → impacto fraco; busque campos.
- Introspecção aberta sem exploração → informativo, não IDOR.
- Mutation retorna sucesso mas o objeto de B não mudou (validação no backend).

## Orçamento e parada

- Uma query de leitura com dado único de B já prova; não faça dump em massa.
- Para mutations, prove em objeto controlado de B e reverta.
- Se introspecção está fechada, mapeie por tráfego (2–3 operações) antes de
  testar às cegas.
