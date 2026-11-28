---
title: Access Control — Escalação de privilégios em RBAC
tags: [access, rbac, privilege-escalation, roles, permissoes, auto-atribuicao, grupo, admin, mass-assignment]
upstream: hexbrainai.com (HackerOne #605720 HackerOne, #2281075 Teleport, #493324 GitLab, #273099 Shopify, #1032468 X, #1596663 Reddit)
---

# Access Control — escalação de privilégios em RBAC

> RBAC quebra quando o **próprio usuário** controla o papel/permissão que deveria
> ser atribuído só por admin. A prova é o papel elevado **efetivo** (ação admin
> funcionando), não o campo `role=admin` refletido.

## Quando usar

- Há edição de membro/perfil/grupo com campos `role`, `permissions`, `groups`,
  `is_admin`, `scope`.
- Papéis: member → admin/owner, readonly → editor, analyst → admin.
- Você vê o objeto "grupo/team/membership" na API.

## 1. Auto-atribuição de papel

HackerOne #605720: membro com uma permissão (`Program`) podia **adicionar
permissões arbitrárias** (ex.: `Admin`) ao próprio grupo em `/TEAM/groups` →
escalava a admin. `readonly` ainda vazava grupos/usuários/permissões.

```http
PATCH /api/teams/TEAM/groups/ME
{"permissions": ["Admin"]}
```

Teleport #2281075: "access list owner" escalava para o papel mais alto. X #1032468:
app read-only publicava/apagava fleets (escopo além do papel).

Teste: adicione `Admin`/`Owner` ao seu próprio membro/grupo e veja se a ação admin
passa a funcionar.

## 2. Mass assignment de papel no update

```http
PUT /api/users/me
{"name":"x","role":"admin","is_admin":true,"permissions":{"*":true}}
```

Se o backend aplica campos não previstos (mass assignment), você sobe de papel.
Compare com o update legítimo (que não envia `role`).

## 3. Permissão revogada mas ainda ativa

Shopify #273099: revogar `manage shops` **não deslogava** o staff das áreas admin
das lojas já abertas → ele continuava mudando a loja. Padrão: a permissão é
checada no login, não por requisição.

Teste: como staff, abra a sessão admin; como owner, revogue a permissão; com a
sessão antiga, tente a ação — se ainda funciona, é falha de invalidação.

## 4. Papel via convite/múltiplos convites

Reddit #1596663: aceitar **múltiplos convites** com papéis diferentes da mesma
org criava um admin "oculto" que o owner não removia. Ver
`access-multi-tenant-e-organizacao`.

## 5. Escalação via impersonation

GitLab #493324: enquanto o admin **impersonava** o atacante, o atacante revogava
as outras sessões e mantinha a impersonated → virava admin. Padrão: a sessão de
impersonation não é invalidada/limitada.

## 6. Confirmar a elevação

| Prova | Como |
|---|---|
| ação admin funciona | chame endpoint só-admin com a sessão de A |
| papel refletido + efeito | `GET /me` mostra `admin` **e** ação admin passa |
| outro usuário afetado | A (agora admin) altera B |

Sem a **ação admin funcionando**, `role=admin` no JSON é só um campo ignorado.

## Evidência mínima (`record_finding`)

- `endpoint` + `method` + o campo de papel/permissão injetado.
- `evidence`: (a) o papel elevado em `GET /me` **e** (b) uma ação admin
  executada por A com sucesso.
- `control_evidence`: A (papel baixo) recebendo 403 na mesma ação antes da
  escalada; e a atribuição legítima feita por C.
- `actors`: papel inicial de A e o papel alcançado.

## Cobertura (`record_coverage`)

- `auto-atribuicao` — adicionar papel/permissão a si mesmo?
- `mass-assignment` — `role`/`is_admin` aceitos no update?
- `revogacao` — permissão revogada ainda ativa?
- `impersonation` — sessão de impersonation abusável?
- `acao-admin` — ação privilegiada confirmada?

## Falsos positivos e kill signals

- `role=admin` aceito no body mas o backend usa a sessão (campo cosmético).
- Ação admin ainda retorna 403 após a "escalada".
- A permissão já era do papel de A.
- Mudança só de UI (menu admin aparece) sem acesso real.
- Papel aplicado só após **re-login** e re-login mantém o papel antigo.

## Orçamento e parada

- Sempre confirme a **ação admin** após elevar; senão é campo ignorado.
- Prove em conta controlada; reverta o papel ao final.
- Se revogação é o vetor, teste com sessão já aberta (não re-login).
