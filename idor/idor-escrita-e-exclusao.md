---
title: IDOR — Escrita, exclusão e ações destrutivas
tags: [idor, escrita, exclusao, delete, put, patch, method-swap, destrutivo, integridade]
upstream: hexbrainai.com (HackerOne #1819832 Snapchat, #1969141 HackerOne, #1475520 TikTok, #1661113 Reddit, #2028450 Rocket.Chat, #1213237 Reddit, #819807 Nextcloud, #380410 Pornhub, #681473 Pornhub, #2382484 Mozilla)
---

# IDOR — escrita, exclusão e ações destrutivas

> IDOR de leitura vaza dados; IDOR de escrita **quebra a integridade** e costuma
> pagar mais. A prova não é o `200`: é o objeto da vítima **alterado ou
> removido** depois da ação feita com a sua sessão.

## Quando usar

- O endpoint aceita `PUT`/`PATCH`/`POST`/`DELETE` sobre um objeto com ID.
- Você já provou leitura (`idor-deteccao-e-metodologia`) e quer escalar impacto.
- Funções de "delete", "remove", "archive", "cancel", "update", "move",
  "transfer", "wipe", "revoke".

## 1. Não pare no GET: method swap

Um mesmo path costuma ter controles diferentes por verbo:

```http
GET    /api/messages/123     -> 403 (checa dono)
DELETE /api/messages/123     -> 200 (não checa)   # IDOR de exclusão
```

Teste a matriz de verbos do objeto. Exemplo real (Rocket.Chat #2028450): após sair
de um canal você **não** vê a opção de apagar a mensagem na UI, mas o
`POST /api/v1/method.call/deleteMessage` aceita o `id` e apaga mesmo assim.

## 2. Escrita de campos reversíveis primeiro

Antes de destruir, prove escrita com um campo **reversível e observável**:

```http
PATCH /api/users/ID_DA_VITIMA
Content-Type: application/json
Cookie: session=SESSAO_A

{"name":"IDOR_TESTE_A"}
```

Verifique como **B** (a vítima) que o nome mudou. Depois **reverta**. Isso prova
integridade sem dano permanente.

> Exemplo (Reddit #1661113): trocar o `id` do link de perfil de qualquer usuário
> permitia renomear/alterar as redes sociais da vítima — escrita persistente no
> perfil.

## 3. Exclusão: uma linha controlada, nunca em massa

Exclusão é irreversível. Regras:

- Use a **sua** conta B como vítima controlada (você recria o dado).
- Apague **um** objeto de B e comprove que ele sumiu para B.
- **Não** apague dados reais de terceiros nem faça "delete all" para provar —
  isso é dano, não PoC.

Casos reais que mostram o impacto sem exigir que você repita:

- Snapchat #1819832: `DeleteStorySnaps` com `ids` de outro usuário → apaga o
  Spotlight de qualquer criador.
- TikTok #1475520: `draft_order_id` de outro usuário → apaga tickets de suporte.
- Reddit #1213237: `DELETE` sem checagem de dono → potencial de apagar **4,4M** de
  mensagens privadas do RedditGifts.
- Nextcloud #819807: `settings/personal/authtokens/wipe/{id}` com ID de outro
  usuário marca o dispositivo da vítima para **wipe** remoto.
- Mozilla #2382484: apagar e-mail secundário de outra conta pelo ID do e-mail.

## 4. Ações de estado, não só CRUD

IDOR também aparece em "ações" que mudam estado de um objeto:

- `cancel` pedido/reserva/assinatura (MercadoLibre #2495989: cancelar vendas de
  outros vendedores);
- `accept`/`leave` evento (LinkedIn #1734639: forçar presença/remoção);
- `transfer`/`move` conteúdo (Automattic #915127: mover conteúdo de outro);
- `revoke`/`wipe`/`destroy` (Nextcloud #819807; Mozilla #3154983).

Trate todo verbo de ação como candidato a IDOR: troque o ID do alvo e observe o
efeito na vítima.

## 5. Mass assignment junto com IDOR

Quando o corpo aceita `{"id": ..., "owner_id": ..., "role": ...}`, troque o `id`
**e** tente sobrescrever o dono:

```json
{"id": 999, "owner_id": 1, "is_admin": true}
```

Se o servidor confia no `owner_id` do corpo em vez de derivar da sessão, você
"transfere" o objeto para si (ou o contrário). Ver `idor-cross-tenant-e-admin`.

## 6. Prova de escrita/exclusão

| Situação | Como registrar |
|---|---|
| Escrita persistente observada por B | `confidence: high`, `evidence` = antes/depois |
| Exclusão de objeto controlado de B | `confidence: high`, `evidence` = 404/ausência após |
| Status 200 sem confirmação do efeito | `confidence: medium` — não é prova sozinho |
| Efeito só na sua própria conta | não é IDOR |

## Evidência mínima (`record_finding`)

- `endpoint` + `method` + corpo exato (ID trocado, campo alterado).
- `evidence`: captura **antes** (objeto de B intacto) e **depois** (alterado/
  ausente) — ambas obtidas como B.
- `control_evidence`: a mesma requisição com o seu próprio ID (funciona para você)
  e com o ID de B usando a sessão de B (comportamento normal).
- `reproduction`: passos numerados + verbo + payload; inclua o `curl`.

## Cobertura (`record_coverage`)

- `verbos` — GET/PUT/PATCH/DELETE/POST testados por objeto.
- `escrita` — campo reversível alterado em B? (sim/não)
- `exclusao` — objeto de B removido? (sim/não/não-testado por segurança)
- `acao` — cancel/transfer/wipe/revoke testados?
- `mass-assignment` — `owner_id`/`role` aceitos do corpo?

## Falsos positivos e kill signals

- `200` mas o objeto **não** mudou (servidor ignorou o ID e usou a sessão).
- Exclusão só do **seu** objeto (não é IDOR).
- Ação idempotente que retorna sucesso sempre (ex.: "mark as read") sem afetar
  outro dono.
- Mudança apenas em **cache local**/UI, sem persistência no backend.
- `DELETE` retorna 200 mas o recurso continua acessível (soft-delete revertido) —
  confirme com B.
- **Nunca** registre como prova uma exclusão real de terceiro; use conta
  controlada.

## Orçamento e parada

- Sempre prove escrita reversível antes de qualquer exclusão.
- Uma linha controlada basta para demonstrar o vetor; não amplie o dano.
- Se a escrita não persiste para B, é `medium` no máximo — registre a limitação.
