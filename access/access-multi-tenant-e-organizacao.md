---
title: Access Control — Multi-tenant, organização e convites
tags: [access, multi-tenant, organizacao, convite, collaborator, takeover, org, workspace, invite]
upstream: hexbrainai.com (HackerOne #270981 Shopify collaborator, #2885269 Shopify Partners, #809816 Helium org takeover, #1596663 Reddit hidden admin, #1551176 Reddit invites, #3459285 Stripo cross-tenant)
---

# Access Control — multi-tenant, organização e convites

> Em multi-tenant, a fronteira é a **organização/workspace**. Quebra quando:
> convite é auto-aprovado, colaborador entra sem aceite do dono, ou um tenant lê
> dado de outro. O impacto sobe para Critical quando vira **takeover de org**.

## Quando usar

- O produto tem orgs/workspaces/lojas/times e **convites** (member, collaborator,
  owner).
- Você vê `org_id`, `team_id`, `partner_id`, `invite_id`, `role` de convite.
- Fluxo de "integrar contas"/"juntar lojas"/"aceitar convite".

## 1. Colaborador auto-aprovado

Shopify #270981: o código que converte "usuário existente em colaborador"
**não checava o tipo** da conta; um colaborador em `pending` virava `active` →
o partner aprovava o próprio pedido **sem interação do dono da loja** → login em
qualquer loja com permissão total.

Teste: peça para entrar como colaborador numa loja controlada de B e veja se a
conta vira `active` sem o dono aceitar.

## 2. Convite sem verificação de e-mail

Shopify Partners #2885269: convite para Partners **não exigia** verificação do
link; um membro de baixo privilégio **via o e-mail do owner convidado**, criava
conta com esse e-mail e aceitava o convite → virava owner.

```http
GET /partners/invites            # revela e-mail do convidado
POST /signup {"email":"owner@vitima"}   # cria conta com e-mail alheio
POST /partners/invites/ID/accept        # aceita e vira owner
```

Ver `access-email-verification-e-sso` para o bypass de verificação em si.

## 3. Múltiplos convites → admin oculto

Reddit #1596663: aceitar **vários convites com papéis diferentes** da mesma org
criava um admin que o owner **não conseguia remover**. Teste aceitar convite
`member` + convite `admin` da mesma org e ver o papel efetivo.

Reddit #1551176: adicionar o campo `email` extra num request de convite permitia
**aceitar convite de outro** (ads team) em nome do convidado.

## 4. Takeover de organização

Helium #809816: "Organization Takeover". Stripo #3459285: cross-tenant via projeto
deletado — dado de outro tenant acessível após exclusão (objeto órfão reutilizado).

Padrão: objeto deletado/arquivado mantém referência e é reivindicável; teste
acessar projeto/org **deletado** de outro tenant.

## 5. Fronteira de tenant no dado

```http
GET /api/orgs/ORG_B/invoices
Cookie: session=SESSAO_ORG_A
```

Se retorna dado de ORG_B → cross-tenant. Ver `idor-cross-tenant-e-admin`.

## 6. Confirmar

| Prova | Como |
|---|---|
| colaborador ativo sem aceite | status `active` na loja de B |
| convite aceito por e-mail alheio | conta criada com e-mail de B + acesso |
| admin oculto | A (via convites) executa ação admin na org de B |
| cross-tenant | dado único de ORG_B na sessão de ORG_A |

## Evidência mínima (`record_finding`)

- `fluxo` (convite/colaborador/tenant) + o campo manipulado.
- `evidence`: status `active`/papel elevado **e** ação na org de B; ou dado de
  ORG_B na sessão de ORG_A.
- `control_evidence`: o fluxo normal exigindo aceite do dono; e a fronteira de
  tenant funcionando com orgs que você não controla.
- `actors`: org/tenant de A e de B.

## Cobertura (`record_coverage`)

- `colaborador-auto` — vira ativo sem dono?
- `convite-email` — aceito com e-mail alheio?
- `multi-convite` — papéis combinados?
- `org-takeover` — org de B assumida?
- `cross-tenant` — dado de outro tenant?

## Falsos positivos e kill signals

- Convite exige **aceite do dono** e verificação de e-mail.
- Colaborador fica `pending` até aprovação.
- Você aceitou um convite **seu** (não é bypass).
- Cross-tenant retorna 403/404.
- Objeto deletado **não** é reivindicável (hard delete).

## Orçamento e parada

- Configure duas orgs/lojas controladas (A e B) antes de testar.
- Prove o efeito (ativo/owner/dado de B); não escale em org real.
- Se o convite exige aceite + verificação, registre e siga.
