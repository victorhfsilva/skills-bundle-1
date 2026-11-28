---
title: IDOR — Detecção, dois atores e mapa de objetos
tags: [idor, deteccao, metodologia, dois-atores, objeto, replay, triagem, bola]
upstream: hexbrainai.com (classe IDOR, 373 relatórios), core-bug-bounty.md (IDOR Variants)
---

# IDOR — detecção, dois atores e mapa de objetos

> Regra de ouro: **IDOR é provado quando a identidade A lê ou altera um objeto da
> identidade B usando a própria sessão de A**. Um `200` trocando o número não é
> prova: é preciso ver o dado da vítima no corpo e provar que a vítima não é você.

## Quando usar

- Primeiro passo de qualquer caçada de IDOR (`--focus idor`).
- Sempre que uma requisição carrega um identificador de objeto: path segment,
  query, corpo JSON, campo de formulário, header, mensagem de WebSocket/GraphQL.
- Antes de escolher a técnica: o **tipo de identificador** e o **verbo** decidem
  a skill (`idor-identificadores-e-enumeracao`, `idor-escrita-e-exclusao`,
  `idor-graphql-e-node`, `idor-cross-tenant-e-admin`).

## 1. Montar o mapa de objetos (antes de atacar)

Percorra a aplicação como A e anote **todo** valor que parece identificar um
objeto. Para cada um registre:

| Campo | O que anotar |
|---|---|
| onde aparece | path / query / body / header / WS / GraphQL |
| formato | inteiro sequencial, UUID, base64/GID, hash, e-mail, username |
| verbo(s) | GET lê? PUT/PATCH/DELETE altera? POST cria? |
| dono | é seu? é de outro usuário? é de outra organização? |
| controle | a resposta muda quando você troca o valor? |

IDs típicos para mapear: `id`, `user_id`, `account_id`, `org_id`, `team_id`,
`project_id`, `invoice_id`, `order_id`, `report_id`, `attachment_id`,
`document_id`, `file_id`, `message_id`, `conversation_id`, `payment_id`,
`device_id`, `key_id`, `migration_id`, `tag_id`, `asset_id`.

## 2. Dois atores (A atacante, B vítima)

Sem dois atores você não distingue "funciona" de "é meu próprio dado". Prepare:

- **A** — sua conta de atacante (é com a sessão dela que você testa).
- **B** — uma segunda conta sua (vítima controlada), com **dados distintos e
  reconhecíveis** (nome, e-mail, endereço, valores únicos).

Coloque em B um dado que só pode vir de B (ex.: e-mail `vitima+idor@…`,
endereço "Rua IDOR 456", um documento com texto único). Assim, quando o corpo
trouxer esse valor, a prova é inequívoca.

> Quando o alvo permite, um terceiro ator (C, admin/outra org) amplia o mapa de
> escalonamento vertical — ver `idor-cross-tenant-e-admin`.

## 3. Baseline e replay controlado

1. Como **B**, faça a ação e **salve a requisição crua** (Burp → "Save item" /
   `req.txt`) com B autenticado.
2. Como **A**, repita a mesma ação e salve a sua requisição.
3. Troque **apenas o identificador** da requisição de A pelo identificador de B,
   mantendo os headers/cookies **de A**.
4. Compare corpo, status e efeitos colaterais.

```bash
# exemplo: replay de A contra o objeto de B
curl -s -X GET "https://ALVO/api/orders/ID_DE_B" \
  -H "Cookie: session=SESSAO_DE_A" -o resp_A.html
curl -s -X GET "https://ALVO/api/orders/ID_DE_B" \
  -H "Cookie: session=SESSAO_DE_B" -o resp_B.html
diff <(jq -S . resp_A.html) <(jq -S . resp_B.html)   # iguais = IDOR de leitura
```

Se `resp_A` contém os dados de B, é leitura indevida. Para escrita/exclusão, o
teste é o **efeito** em B (o dado mudou/sumiu?), não o status.

## 4. Matriz mínima de verbos por objeto

Não pare no GET. Para cada objeto mapeado, tente todos os verbos que o endpoint
aceita:

```
GET     → lê o objeto de outro?
PUT     → sobrescreve o objeto de outro?
PATCH   → altera campo do objeto de outro?
DELETE  → apaga o objeto de outro?
POST    → cria/associa em nome de outro? (ex.: adicionar usuário secundário)
```

A tabela completa de variantes (path, body, batch, nested, method swap, header)
está em `core-bug-bounty.md` → "IDOR Variants (10 Ways to Test)". Esta skill é o
**método**; as outras skills aprofundam cada variante.

## 5. Onde o identificador costuma vazar

Para atacar de verdade você precisa do ID da vítima. Fontes comuns:

- resposta de **outro endpoint** seu que embute IDs de terceiros;
- **perfil público** / página de compartilhamento (ex.: `fsd_profile`,
  `NewsletterId`, `seriesUrn`);
- **e-mail/notificação**, export, PDF, recibo, preview de anexo;
- **GraphQL**: `node(id: "gid://…")`, IDs em `data.*.edges[].node.id`;
- **wayback/arquivo**: URLs antigas com UUIDs que eram públicas;
- IDs **incrementais** (o vizinho ±1 é a vítima).

Detalhes de formato e colheita em `idor-identificadores-e-enumeracao`.

## 6. Confirmar antes de escalar

Ordem barata → cara:

1. **Leitura** de um campo único de B com a sessão de A (prova mais limpa).
2. **Escrita** de um campo reversível em B, depois reverta.
3. **Exclusão/ação destrutiva** só com autorização explícita do escopo ou em
   ambiente de teste — nunca apague dados reais de terceiros.

## Evidência mínima (`record_finding`)

- `endpoint` + `method` exatos e o identificador trocado (A→B).
- `evidence`: trecho **literal** da resposta de A contendo o dado único de B.
- `control_evidence`: a mesma requisição com o ID de **A** (mostra o dado de A) e
  a requisição de **B** legítima (mostra o mesmo dado de B) — prova o par.
- `actors`: quem é A, quem é B e qual dado distingue os dois.
- `confidence`: `high` com dado único de B visível; `medium` se só o status mudou
  sem corpo comprovando o objeto.

## Cobertura (`record_coverage`)

Registre cada objeto/verbo testado com resultado explícito:

- `mapa-objetos` — quantos IDs mapeados e em que local.
- `leitura` — GET de outro usuário retornou dados? (sim/não por objeto)
- `escrita` — PUT/PATCH/DELETE afetou outro usuário?
- `dois-atores` — a prova usou A e B distintos?
- `negativos` — objetos testados que deram 403/404 (também é resultado).

## Falsos positivos e kill signals

- `200` com corpo **vazio** ou com o **seu** dado (não é IDOR — é o seu objeto).
- Troca de ID retorna `403`/`404`/redirect para login → há checagem de dono.
- Dado "de outro usuário" é, na verdade, **público por design** (perfil público,
  listagem aberta): não é IDOR.
- `200` de GraphQL com `errors` e `data: null` → não retornou o objeto.
- Você usou a sessão de B para ler B (isso é o normal, não é falha).
- Diferença só de timestamp/ordenação (diff ruidoso) — normalize antes de julgar.

## Orçamento e parada

- Mapeie objetos e verbos **antes** de disparar payloads; evita "não tem IDOR"
  por olhar só o GET.
- 2 ciclos sem diferença entre A e B → registre os negativos e passe ao próximo
  objeto/endpoint.
- Nunca faça exclusão em massa para "provar": uma linha controlada basta.
