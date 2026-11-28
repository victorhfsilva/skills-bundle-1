---
title: IDOR de PII e exposição de dados
tags: [idor, pii, dados, pedido, curriculo, assinante, analytics, mod-log, video-privado, fatura, billing]
upstream: hexbrainai.com (HackerOne #1773609 MTN, #2524562 WakaTime, #1323406 Affirm, #1777095 LinkedIn, #1716300 LinkedIn, #1116387 Uber, #1658418 Reddit, #2868084 TikTok, #2965357 Autodesk, #2962056 Autodesk, #751577 Nord)
---

# IDOR de PII e exposição de dados

> A forma mais comum e mais paga de IDOR é a **leitura de dados de outro
> usuário**: pedidos, currículos, assinantes, analytics, logs, vídeos privados,
> faturas. É Medium quando o dado é trivial; High/Critical quando é PII sensível
> em escala ou leva a fraude.

## Quando usar

- Endpoints que retornam "o meu X" e aceitam um ID/username: `?user=`,
  `/users/{id}`, `/orders/{id}`, `/resumes/{id}`, `/invoices/{id}`.
- Dados que a UI só mostra para o dono, mas a API aceita referência de terceiro.
- Você já mapeou o objeto (`idor-deteccao-e-metodologia`) e quer classificar o
  impacto.

## 1. Pedido / compra / fatura

- WakaTime #2524562: `GET /api/v1/users/current?` com username de outro usuário
  retornava informação de pedidos e dados pessoais.
- Affirm #1323406: trocar `checkout_ari` retornava o pedido completo de outro
  cliente (endereço, pagamentos, produtos).
- Nord #751577: IDOR expunha **dados de pagamento** de qualquer usuário.

O dado típico: nome, e-mail, endereço completo, itens comprados, últimos 4
dígitos do cartão. Colete o **mínimo** e redija (ver `core-evidence-hygiene`).

## 2. Currículos e documentos pessoais

LinkedIn #1777095: recrutador baixava **currículos** sem a permissão adequada,
iterando `file IDs`. O acesso era concedido a recrutores específicos; a falha
permitia acessar currículos de candidatos de **outras** vagas/empresas.

Teste: itere IDs de arquivo de currículo/attachment e veja se retorna PDF de
outra pessoa (ver `idor-unauthenticated-e-arquivos`).

## 3. Listas de assinantes / seguidores / membros

- LinkedIn #1716300: `voyagerPublishingDashSeriesSubscribers?...seriesUrn=...` com
  `NewsletterId` de outra newsletter expunha a **lista de assinantes e detalhes**.
- Tools for Humanity #2381816: `FetchMemberships` vazava nome, e-mail, ID e member
  ID do time de outra org.

O eixo é o ID do "container" (newsletter, time, org) — troque-o.

## 4. Analytics e estatísticas privadas

- Uber #1116387: IDOR vazava **analytics de qualquer restaurante** no Uber Eats.
- X/MoPub #544329: `orderKeys` de outros usuários vazavam estatísticas de pedidos.

Analytics privado costuma ser Medium, mas pode revelar volume de vendas/receita →
High quando sensível ao negócio.

## 5. Logs de moderação e conteúdo privado

- Reddit #1658418: `subredditName` no `gql.reddit.com` permitia puxar **mod logs**
  de qualquer subreddit (público ou restrito).
- TikTok #2868084: endpoint expunha **vídeos de contas privadas**.
- TikTok #1733627: mudar a privacidade ("Who Can View") de uma Memory alheia.

## 6. Perfil e foto

- Autodesk #2965357: `id` no update de perfil permitia **editar** perfil de outro.
- Autodesk #2962056: trocar `id` mudava a **foto de perfil** de outro usuário.
- MTN #1773609: IDOR em `mtnmobad.mtnbusiness.com.ng` → **PII leakage** em massa.

## 7. Classificar o impacto (o que eleva a severidade)

| Dado exposto | Severidade típica |
|---|---|
| Nome/username público | baixo/informativo |
| E-mail, telefone | Medium |
| Endereço, dados de pedido | Medium/High |
| Currículo, documento, PII sensível | High |
| Pagamento (cartão), credenciais | High/Critical |
| PII em massa / de grupo sensível (ex.: militares) | Critical |

## Evidência mínima (`record_finding`)

- `endpoint` + `id` trocado + `auth_state`.
- `evidence`: trecho **mínimo** da resposta com o dado de B (redigido).
- `control_evidence`: seu ID retornando seu dado; e B legítimo retornando o mesmo
  dado (prova o par A↔B).
- `scale`: um objeto (não dump em massa) + indicação de que o ID é enumerável.

## Cobertura (`record_coverage`)

- `tipo-de-dado` — pedido / currículo / assinante / analytics / log / mídia?
- `enumeravel` — o ID da vítima é obtível/sequencial?
- `volume` — um objeto controlado basta; registre se é enumerável em massa.
- `redacao` — PII real mascarada na evidência?

## Falsos positivos e kill signals

- Dado é **público por design** (perfil público, post aberto, analytics público).
- A resposta retorna só o **seu** dado (backend ignora o ID).
- Retorna metadados não sensíveis (contagem, timestamp) sem PII.
- Currículo/arquivo é um **share link** intencional.
- Você acessou com a conta que **tem** permissão (ex.: recrutador da mesma vaga).

## Orçamento e parada

- Um objeto de B com dado único é suficiente; não faça dump de PII em massa.
- Redija nomes/e-mails/telefones reais; guarde só o suficiente para provar.
- Se o dado é público, registre `não é IDOR` e siga para outro objeto.
