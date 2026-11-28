---
title: Access Control — BOLA / IDOR de objeto e dado privado
tags: [access, bola, idor, objeto, cross-tenant, graphql, node, busca, dado-privado, email]
upstream: hexbrainai.com (HackerOne #698579 LINE, #837400 Semrush, #692252 GitLab, #723118 Razer, #792927 HackerOne, #473742 Starbucks, #863983 Mail.ru, #337755 LinkedIn, #642515 Nextcloud)
---

# Access Control — BOLA / IDOR de objeto e dado privado

> Broken Object Level Authorization (BOLA) é o IDOR do ponto de vista de
> autorização: o objeto é referenciado por ID e o servidor **não verifica** que
> ele pertence ao chamador. Aqui o foco é a **fronteira de dado** — leitura de
> objeto privado, vazamento por busca, e-mail de usuário.

## Quando usar

- Endpoint aceita ID de objeto e retorna dado de outro dono.
- Recursos "privados" acessíveis por busca, GraphQL `node()`, ou campo de
  e-mail/username.
- Você já mapeou papéis (`access-deteccao-e-metodologia`); esta skill aprofunda o
  **objeto**.

## 1. Leitura de objeto de outro dono

Razer #723118: endpoint de API vazava informação sensível de usuário. Semrush
#837400: IDOR em `market.semrush.com`. Sempre troque o ID e confirme o dado de B.

```http
GET /api/users/ID_DE_B/profile
Cookie: session=SESSAO_A
```

Se retorna PII de B → BOLA. Ver `idor-deteccao-e-metodologia` para o método de
dois atores e `idor-graphql-e-node` para `node()`.

## 2. Vazamento por busca / indexação (o sutil)

GitLab #692252: a **busca de grupo** retornava MRs, código e commits marcados como
"not public" de projetos privados — sem nem estar logado. O objeto "privado" era
alcançável por uma query agregada.

```http
GET /search?group_id=9970&scope=merge_requests&search=*
GET /search?group_id=9970&scope=blobs&search=*
```

Teste **cada escopo** de busca (`issues`, `merge_requests`, `blobs`, `commits`,
`wiki`, `snippets`) contra um grupo com projeto privado que você controla.

## 3. E-mail / identidade por campo secundário

HackerOne #792927: com o **username**, era possível consultar o **e-mail** do
usuário via tipo GraphQL `ReportInvitation`. LinkedIn #337755: deletar post de
outro usuário/empresa.

```graphql
{ user(username:"vitima") { email } }
```

Campos que revelam identidade: `email`, `phone`, `recoveryEmail`, `realName`.
Teste pedir esses campos de um username público.

## 4. Dado privado em recurso compartilhado

Nextcloud #642515: usuário apagava dados em pastas compartilhadas às quais **não**
tinha autorização. Mail.ru #863983: acesso cross-organization. Starbucks #473742:
GraphQL retornava address book de contas com username `undefined` (parâmetro
indefinido virou objeto compartilhado).

Padrão: o objeto "compartilhado"/"público" herda permissões erradas — testar
delete/edit em pasta compartilhada, projeto compartilhado, doc colaborativo.

## 5. GraphQL e campos de objeto

```graphql
{ node(id:"gid://app/PrivateThing/ID_DE_B") { ... on PrivateThing { secret } } }
```
Ver `idor-graphql-e-node`. Aqui o ponto é **field-level**: mesmo objeto seu pode
expor campo de outro escopo.

## 6. Provar o cruzamento

| Prova | Como |
|---|---|
| dado único de B | e-mail/nome/ID exclusivo de B no corpo |
| sessão de A | headers/cookies são de A |
| controle | mesmo request com ID de A retorna dado de A |

## Evidência mínima (`record_finding`)

- `endpoint` + `method` + ID/campo trocado + `auth_state`.
- `evidence`: dado único de B na resposta (redigido).
- `control_evidence`: ID de A retornando dado de A; e B legítimo retornando o
  mesmo dado (par A↔B).
- `scale`: um objeto controlado; indique se é enumerável.

## Cobertura (`record_coverage`)

- `objeto` — leitura de objeto de B?
- `busca` — escopos de busca testados?
- `identidade` — e-mail/telefone por username?
- `compartilhado` — pasta/projeto/doc compartilhado?
- `graphql` — node()/campo sensível?

## Falsos positivos e kill signals

- Dado é **público por design** (perfil público, post aberto).
- Retorna só o **seu** dado (backend ignora o ID).
- `data:null`/`errors` do GraphQL.
- Busca retorna só itens que você já pode ver.
- E-mail mascarado (`v***@x.com`) sem o valor completo.

## Orçamento e parada

- Um objeto controlado de B basta; não dumpe a base.
- Redija PII; guarde só o trecho que prova o acesso.
- Se a busca é o vetor, teste os escopos uma vez e documente.
