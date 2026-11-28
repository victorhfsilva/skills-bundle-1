---
title: Misconfig — Exposição de painéis, serviços internos e logging
tags: [misconfig, info-disclosure, painel, confluence, servico-interno, cloudtrail, logging, observabilidade]
upstream: hexbrainai.com (HackerOne #3113398 Confluence, #2082680 support ticket, #1258871 Shopify Cortex, #3022516 AWS CloudTrail, #3780277 AWS S3 Tables)
---

# Misconfig — exposição de painéis, serviços internos e logging

> Serviços de observabilidade, documentação e suporte ficam expostos por engano e
> dão acesso a **conteúdo interno**. Logging ausente (CloudTrail) permite
> **enumeração silenciosa** de permissões. A prova é o conteúdo/efeito concreto.

## Quando usar

- Recon encontra subdomínios/portas de: Confluence, Cortex/Grafana, Loki,
  Prometheus, Kibana, Jenkins, portais de suporte.
- Você tem credenciais de cloud (ou nenhuma) e quer testar enumeração silenciosa.
- Um portal de suporte/documentação entrega conteúdo interno.

## 1. Painéis e serviços internos expostos

- Shopify Cortex #1258871: `cortex-ingest.shopifycloud.com` com `/config`,
  `/debug/pprof/`, `/debug/pprof/cmdline?debug=1` **sem auth** → info disclosure.
- HackerOne #3113398: acesso externo à **documentação interna** (Confluence) via
  misconfig de sistema de suporte → ver/editar conteúdo interno.

```bash
# serviços de observabilidade comuns
for p in /config /metrics /debug/pprof/ /api/v1/status /-/healthy /login; do
  curl -s -o /dev/null -w "%{http_code} $p\n" "https://SERVICO$p"
done
```

O que procurar: `/config` (config com segredos), `pprof/cmdline` (flags),
`/metrics` (nomes internos), dashboards sem login.

## 2. Portal de suporte / documentação

- HackerOne #2082680: registrar e criar ticket **como outra pessoa** no suporte
  → impersonation/IDOR em fluxo de suporte.
- Confluence/Notion/SharePoint internos acessíveis sem auth.

Teste: abra o portal, tente acessar espaços/documentos internos, criar ticket
com identidade de outro, ou recuperar conteúdo de "cliente".

## 3. Logging ausente → enumeração silenciosa (cloud)

AWS #3022516 / #3780277: endpoints **não-produção** de serviços (Forecast, S3
Tables) aceitavam IAM credentials normais mas **não logavam no CloudTrail**. Um
atacante com credencial comprometida testa permissões sem ser detectado.

```
chamada normal (produção)  -> gera CloudTrail
chamada endpoint non-prod  -> NÃO gera CloudTrail  -> enumeração invisível
```

Impacto: o atacante descobre o que a credencial pode fazer sem deixar rastro. É
`Insufficient Logging` (CWE-778), Medium.

## 4. Escalar exposição para impacto

| Exposição | Impacto |
|---|---|
| `/config` com credenciais | ATO / Critical |
| Confluence interno | vazamento de docs / High |
| `pprof/cmdline` com flags/segredos | info / Medium |
| ticket como outro usuário | impersonation / High |
| endpoint não logado | enumeração silenciosa / Medium |

Use o acesso **uma vez** para provar; não exfiltre conteúdo em massa.

## Evidência mínima (`record_finding`)

- `servico` + `endpoint` + estado de auth.
- `evidence`: trecho mínimo do conteúdo interno (redigido) ou a resposta que prova
  o acesso (ex.: dashboard sem login).
- `control_evidence`: um endpoint irmão **protegido** (401/403) ou a versão
  produção que **loga** (para o caso CloudTrail).
- `impact`: o que o acesso permite.

## Cobertura (`record_coverage`)

- `servico` — qual painel/serviço?
- `auth` — sem auth / baixo privilégio?
- `conteudo` — dado interno presente?
- `logging` — ação logada? (para cloud)
- `impacto` — ATO / vazamento / enumeração.

## Falsos positivos e kill signals

- Painel exposto mas **somente leitura** sem conteúdo sensível → Low.
- `/metrics` público sem segredos → best-practice.
- Confluence acessível mas só páginas públicas.
- Endpoint "não logado" que na verdade loga em outro serviço (verifique).
- Ticket criado mas **vinculado** ao seu próprio usuário.

## Orçamento e parada

- Confirme auth e conteúdo antes de escalar; muitos painéis são honeypot.
- Um trecho interno basta; não baixe o Confluence inteiro.
- Para logging, prove a ausência de log com uma chamada controlada e janela de
  espera; registre a limitação.
