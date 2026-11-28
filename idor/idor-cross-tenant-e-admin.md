---
title: IDOR cross-tenant e escalonamento vertical
tags: [idor, cross-tenant, vertical, admin, org, team, owner-id, rbac, bola, bfla]
upstream: hexbrainai.com (HackerOne #984965 TikTok, #2381816 Tools for Humanity, #3560256 GitHub, #980511 Shopify, #2756402 Mars, #2291999 LinkedIn, #3604288 LinkedIn, #415081 PayPal)
---

# IDOR cross-tenant e escalonamento vertical

> IDOR horizontal é "mesmo papel, outro usuário". **Cross-tenant** é "outra
> organização" e **vertical** é "outro papel (admin)". Ambos são a mesma falha
> (objeto referenciado sem checagem de dono), mas o impacto sobe de Medium para
> Critical e o pagamento acompanha.

## Quando usar

- O produto tem **organizações, times, workspaces, tenants** (multi-tenant).
- Existem papéis: owner/admin/member/staff/support.
- Você vê IDs de `org`, `team`, `workspace`, `account`, `shop`, `tenant`,
  `company`, `owner_id`, `ownerId` em path, corpo ou GraphQL.
- Um endpoint admin (`/admin/...`, `*Settings`, `*Config`) aceita IDs.

## 1. Cross-tenant: o teste do objeto da org B

Com duas orgs suas (Org A do atacante, Org B da vítima):

```http
GET /api/orgs/ORG_B/invoices/INV_B
Cookie: session=SESSAO_DA_ORG_A
```

Se retornar a fatura da Org B, você atravessou o tenant. Faça para leitura **e**
escrita. Caso real (Tools for Humanity #2381816): `FetchMemberships` via GraphQL
vazava nome, e-mail, ID e member ID do time de outra organização.

> TikTok #984965: `AddRulesToPixelEvents` permitia **adicionar/editar/apagar**
> regras de pixel de qualquer outro anunciante — cross-tenant de escrita.

## 2. `owner_id` no corpo vs. ID no path

A falha clássica: o backend valida o **path** (`/repos/{repo}/...`) mas aplica a
ação ao **`owner_id`/`repository_id` do corpo**.

```http
POST /api/orgs/ORG_A/settings/reviewers
{"owner_id": "ORG_B", "reviewer": "user_x"}
```

GitHub #3560256 (CVE-2026-3307): a autorização era verificada no repositório da
URL, mas a ação era aplicada ao repositório do `owner_id` no corpo → modificava a
lista de bypass reviewers de outro repositório. Sempre teste o **descasamento**
entre path e corpo.

## 3. Escalonamento vertical (BFLA)

Vertical = você, usuário comum, chama função de admin/staff:

- Shopify #980511: staff **sem permissões** alterava o e-mail de cliente de outra
  loja via mutation.
- LinkedIn #3604288: usuário acessa analytics de **company pages desativadas** de
  outras empresas.
- LinkedIn #2291999: "Request Services" dava acesso a projetos de outros donos.

Teste: pegue a requisição de um endpoint admin (com um admin seu, conta C) e
reproduza com a sessão do usuário comum A, trocando IDs. Se funcionar, é BFLA.

## 4. IDs de papel/tenant que não deveriam ser controláveis

- `role`, `isAdmin`, `permissions`, `tenant_id`, `org_id` no corpo de
  update/profile (mass assignment → ver `idor-escrita-e-exclusao`).
- `X-Org-ID` / `X-Tenant-ID` / `X-User-ID` headers (ver
  `idor-bypass-e-falsos-positivos`).
- IDs de "membro" que permitem agir em nome de outro (PayPal #415081: adicionar
  usuários secundários de outras contas de negócio).

## 5. Provar o cruzamento de fronteira

Para cross-tenant a prova precisa deixar claro que **Org A ≠ Org B**:

| Prova | Como |
|---|---|
| dado único da Org B | nome de domínio, e-mail, ID de membro que só existe em B |
| sessão da Org A | todos os headers/cookies são de A |
| controle | mesma chamada com o ID da Org A retorna o dado de A |

Para vertical, a prova é: a sessão é de **usuário comum** (papel documentado) e a
ação é de **admin**.

## Evidência mínima (`record_finding`)

- `actors`: Org A (atacante), Org B (vítima), e papel de cada sessão.
- `evidence`: resposta com dado único de B (cross-tenant) ou efeito admin
  (vertical).
- `control_evidence`: chamada com ID de A (dado de A) e chamada legítima de B.
- Para `owner_id`/path mismatch: a requisição mostrando path=A e corpo=B.

## Cobertura (`record_coverage`)

- `cross-tenant-leitura` — leu objeto de outra org?
- `cross-tenant-escrita` — alterou objeto de outra org?
- `owner-id-mismatch` — path vs. corpo divergem?
- `vertical` — usuário comum executou ação de admin?
- `papeis-testados` — member/staff/support vs. admin.

## Falsos positivos e kill signals

- O objeto "de outra org" é, na verdade, **compartilhado/público** (recurso
  publicado, link de compartilhamento).
- A conta A também é membro da Org B (você tem acesso legítimo).
- Ação admin retorna `403` para o usuário comum → RBAC presente.
- `owner_id` no corpo é **ignorado** e o backend usa a sessão (sem descasamento).
- Dado de outra org retornado é só metadado público (nome da empresa), sem PII.

## Orçamento e parada

- Configure as duas orgs antes de testar; sem Org B controlada não há prova.
- Teste primeiro leitura cross-tenant (barato) e só então escrita (controlada).
- Se o backend deriva o tenant da sessão, registre `cross-tenant: não` e foque em
  vertical/BFLA.
