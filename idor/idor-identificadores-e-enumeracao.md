---
title: IDOR — Tipos de identificador e enumeração
tags: [idor, identificador, incremental, uuid, base64, gid, graphql, enumeracao, wayback]
upstream: hexbrainai.com (HackerOne #2207248 Shopify, #2528293 GitLab, #1626508 DoD, #1716300 LinkedIn, #1777095 LinkedIn, #2483666 HackerOne)
---

# IDOR — tipos de identificador e enumeração

> O formato do ID decide o custo do ataque. Inteiro sequencial = enumeração
> trivial; UUID "aleatório" pode vazar em outro endpoint ou no wayback. Nunca
> conclua "não enumerável" sem procurar a origem do identificador.

## Quando usar

- Você já sabe que trocar o ID muda o objeto (`idor-deteccao-e-metodologia`) e
  precisa **obter o ID da vítima** ou **varrer o espaço** de IDs.
- O endpoint usa IDs numéricos, UUIDs, base64, GIDs GraphQL, hashes, e-mail ou
  username.

## 1. Classificar o formato

| Formato | Exemplo | Como obter/enumerar |
|---|---|---|
| Inteiro sequencial | `/invoices/10231` | ±1, varredura, batch |
| Inteiro "timestamp" | `1684312345` | derivar de data conhecida |
| UUID v4 | `01f82084-…-b004-2694d51be433` | **não** enumerável → colher de outra fonte |
| Base64 de `Type:ID` | `VXNlcjoxMjM=` | decodificar, trocar tipo/ID, reencodar |
| GraphQL GID | `gid://shopify/BillingInvoice/123` | trocar o número no GID |
| Hash curto | `/f/ed5ab56bc85699117ba230eb799fd3bf` | procurar em respostas/logs; não enumerar |
| E-mail / username | `?user=victim@x.com` | colher de perfis/listagens |
| URN | `urn:li:fsd_contentSeries:123` | trocar o número final |

Exemplo real (Shopify #2207248): o `BillingInvoice` ID era **numérico e
incremental**, então dava para "dump" de faturas de todas as lojas — PII, endereço
e últimos 4 dígitos do cartão. Formato previsível = impacto em massa.

## 2. Inteiros incrementais: varredura controlada

```bash
# leitura: encontre o seu ID e caminhe para os vizinhos
for id in $(seq 10228 10240); do
  printf "%s " "$id"
  curl -s -H "Cookie: session=SESSAO_A" "https://ALVO/api/orders/$id" \
    | jq -r '.email // .error // "?"'
done
```

Regras:

- **Não** faça varredura cega de milhares de IDs em produção sem autorização —
  pode virar DoS/abuso. Um intervalo pequeno em volta do seu ID já prova.
- Use o **batch** quando existir (`?ids=1,2,3` ou `ids:[...]` no GraphQL) para
  provar em uma requisição (ver `idor-graphql-e-node`).
- Em import/relação (GitLab #743953/#767770), o espaço incremental permite
  "roubar" issues/merge requests de outros projetos por brute force de `id`.

## 3. UUID: colher, não adivinhar

UUID v4 não é enumerável — o ataque depende de **vazamento do UUID**:

- outro endpoint seu que devolve o UUID de terceiros (ex.: lista, notificação,
  preview, PDF, e-mail);
- **perfil público** / página compartilhável (LinkedIn #1734639 usa
  `fsd_profile` retirado do HTML do perfil; #1716300 usa `NewsletterId`);
- **waybackurls / arquivo**: HackerOne #2483666 achou UUIDs de formulários
  privados em URLs antigas via `waybackurls`;
- **respostas GraphQL** que embutem IDs de nós relacionados.

```bash
# colher UUIDs de uma página pública
curl -s "https://ALVO/perfil/vitima" | grep -oE '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}' | sort -u

# URLs antigas com UUIDs
waybackurls ALVO | grep -iE 'form|report|invoice|upload' | sort -u
```

## 4. Base64 / GID / URN: decodificar e recompor

```bash
echo 'VXNlcjoxMjM=' | base64 -d          # -> User:123
echo -n 'User:456' | base64               # -> reencoda com outro ID

# GraphQL GID: troque só o número
gid://shopify/BillingInvoice/1001  ->  gid://shopify/BillingInvoice/1002
gid://hackerone/AsmTag/4979xxxx    ->  outro número
```

O erro comum é trocar o ID mas **quebrar o encoding** (padding, tipo). Decodifique
primeiro, entenda a estrutura `Tipo:ID`, troque o ID, reencodifique igual.

## 5. Quando o "ID" é e-mail / username

Alguns endpoints aceitam o e-mail/username como referência direta
(`/api/v1/users/current?user=victim`, `/group/user/ID1?user=USERID`). Nesse caso
a enumeração é de **identidades**, não de objetos: colha usernames de perfis,
listagens, commits, e-mails de notificação.

## 6. Provas de enumerabilidade

Para afirmar "enumerável", mostre:

1. o seu ID e o ID vizinho retornando **objetos diferentes** (não erro);
2. que o objeto do vizinho pertence a **outra** identidade (dado único);
3. opcionalmente, que o padrão se mantém por alguns incrementos.

Sem (2) você só provou que existe um objeto — pode ser público.

## Evidência mínima (`record_finding`)

- `id_format` e `id_origin` (de onde o ID da vítima foi obtido).
- `evidence`: requisição com o ID da vítima + resposta com o dado único dela.
- `control_evidence`: seu ID e o ID vizinho lado a lado (mostra que o espaço é
  contíguo e que o dado muda de dono).
- Para UUID colhido: o endpoint/arquivo de onde o UUID vazou.

## Cobertura (`record_coverage`)

- `formato` — inteiro / UUID / base64 / GID / hash / e-mail?
- `origem-do-id` — qual endpoint/página entregou o ID da vítima?
- `enumeravel` — incremento ±1 muda o dono? (sim/não/não-testado)
- `batch` — endpoint aceita múltiplos IDs?
- `wayback` — UUIDs antigos encontrados?

## Falsos positivos e kill signals

- IDs incrementais mas o objeto retornado é sempre o **seu** (o servidor ignora o
  ID do path e usa a sessão) → não é IDOR, é ID "cosmético".
- UUID "vazado" que na verdade é um **token público** (share link) — não é IDOR.
- Varredura que só devolve `404` a partir do seu ID → sem vizinhos acessíveis.
- Incremento retorna o mesmo objeto (cache/CDN ignorando o ID) → normalize antes.
- Dado do "vizinho" é público por design (post público, perfil aberto).

## Orçamento e parada

- Um intervalo pequeno (±5) já indica enumerabilidade; não varra a base inteira.
- UUID sem fonte de vazamento → registre `não enumerável` e procure outro caminho
  (perfil público, wayback, outro endpoint).
- Se o batch funciona, use-o para provar múltiplos donos em uma única evidência.
