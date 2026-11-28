---
title: Information Disclosure — GraphQL
tags: [info, disclosure, graphql, introspection, field-level-authz, node, over-fetching, mutation]
upstream: hexbrainai.com class=INFO (HackerOne #489146, #707433, #978143, #715192, #342978, #770209, #877642, #807448, #2032716)
---

# Information Disclosure — GraphQL

> Em GraphQL, a tela mostra 3 campos e o schema expõe 300. O bug clássico é
> **field-level authorization ausente**: o tipo existe, o campo é consultável, e
> nada checa se aquele usuário pode ver aquele campo (e-mail, telefone, token,
> `private_comment`, `vpn_suspended`).

## Quando usar

- O alvo usa GraphQL (`/graphql`, `/api/graphql`, `/v1/graphql`, `/query`).
- O bundle JS contém `operationName`, `query {`, `__typename`, `fragment`.
- Existe uma tela que mostra só parte dos dados de um objeto.

## 1. Introspecção

```bash
curl -s "https://ALVO/graphql" -H 'Content-Type: application/json' \
  -d '{"query":"{__schema{types{name kind fields{name type{name kind ofType{name}}}}}}"}'
```

Se a introspecção está desabilitada em produção, ainda dá para inferir o schema
pelos erros (`"Did you mean ..."`) e pelo bundle. Extraia também os
`operationName` do JS (cada operação real tem a forma de um request legítimo).

## 2. Over-fetching de campos (o coração da skill)

Você tem a query legítima; **adicione** campos sensíveis ao mesmo objeto. Caso
real #489146: `users { email account_recovery_phone_number otp_backup_codes
vpn_credentials { name } facebook_user_id }` — tudo veio sem checagem.

Padrões de campo que valem pedir:

```
email unconfirmed_email phone phone_number account_recovery_phone_number
otp_backup_codes totp_enabled sessions{total_count} calendar_token
vpn_credentials{name} vpn_enabled vpn_suspended private_comment
report_sources internal_flags is_admin is_staff password_hash api_token
```

Descubra os nomes via introspecção (`__type(name:"User"){fields{name}}`) ou por
erro (`Cannot query field "X"`).

## 3. Objetos `node`/`team`/`report` e campos internos

- `team`/`Team`: `vpn_suspended` revelou programa privado (#715192);
  `whitelisted_hackers`/contagem (#342978); `private_comment` (#978143);
  `report_sources` (#770209); `soft_launch_invitations{token}` (#807448).
- `node(id:)` global ID: peça o `node` de outro tipo e veja se o resolver
  aplica authz por tipo.
- Objetos aninhados (`report.participants`, `team.members`) costumam ser o ponto
  onde o filtro "esquece".

## 4. Mutations que devolvem dados de outros

Mutations de convite/collaborator retornam o objeto criado com **dados do
convidado** (#2032716: `SaveCollaboratorsMutation` devolveu o e-mail do hacker
antes de aceitar). Sempre que uma mutation "adiciona alguém", inspecione o
payload de resposta.

## 5. Canais laterais

- **Busca**: termos de relatórios "limited disclosure" retornam no search
  (#685909) — palavras não públicas vazam via hit.
- **Contagens**: `total_count` diferente para existente/inexistente revela
  programas/relatórios privados (#410015, #800109, #871749).
- **Erros**: mensagens diferentes para campo válido/inválido.

## 6. Testar authz (matriz de identidades)

Use **duas** contas (A e B) e repita a mesma query:

| Query | A (dono) | B (outro) | Anônimo |
|---|---|---|---|
| `me { email }` | ok | ok (próprio) | erro |
| `user(id:B){ email }` | ? | ok | ? |
| `team(handle:X){ vpn_suspended }` | ? | ? | ? |

Se B ou anônimo recebe dado de A → disclosure.

## 7. Batching / aliases (quando há rate-limit)

Aliases multiplicam a consulta no mesmo request; útil para enumerar sem estourar
limite:

```graphql
{ a:user(id:1){email} b:user(id:2){email} c:user(id:3){email} }
```

## Fuzzing desta superfície

```bash
# endpoint
ffuf -u "https://ALVO/FUZZ" -w graphql-paths.txt -mc 200,400 -fs 0
# campos por tipo (após introspecção)
curl -s "$GQL" -d '{"query":"{__type(name:\"User\"){fields{name}}}"}' \
  | jq -r '.data.__type.fields[].name'
# depois monte a query com todos os campos e compare com a tela
```

## Evidência mínima (`record_finding`)

- `evidence`: a query + a resposta com o campo privado de **outro** usuário (ou
  anônimo), literal.
- `control_evidence`: a mesma query como o próprio usuário (campo aparece) e
  para um ID inexistente (erro), provando que o dado é de terceiro.
- `confidence`: `high` com PII/token de outro usuário; `medium` se é só
  metadado/contagem.

## Cobertura (`record_coverage`)

- `introspection` — schema obtido?
- `over-fetch` — campos sensíveis testados?
- `node/team/report` — objetos internos consultados?
- `mutation` — resposta de invite/collab inspecionada?
- `matriz-authz` — A/B/anônimo comparados?

## Falsos positivos e kill signals

- Campo pedido retorna `null`/erro de autorização → authz correta.
- Dado do **próprio** usuário autenticado → normal.
- Introspecção desabilitada e query rejeitada com 400 → sem superfície (a menos
  que o bundle dê a query real).
- Contagem pública declarada (ex.: total de reports públicos) → não é achado.
- `vpn_suspended`/flag que é público por design → confirme o impacto real.

## Orçamento e parada

- Introspecção + uma query real do bundle valem mais que fuzz de nomes.
- Prove **uma** over-fetch com PII de terceiro; não enumere milhares de IDs.
- Se todos os campos sensíveis aplicam authz, registre e volte para REST.
