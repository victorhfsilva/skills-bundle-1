---
title: Business Logic — Limites, quotas e contadores
tags: [business, limite, quota, contador, bypass, folders, workspaces, subscribers, plan-limit]
upstream: hexbrainai.com (HackerOne #3104355 Dust, #3226838/#3221185 SingleStore, #3591764 Lovable, #2461737 PortSwigger license, #997070 Nextcloud mail, #2868164 Bykea balance)
---

# Business Logic — limites, quotas e contadores

> Limite de plano/uso existe para separar tiers e proteger recursos. Falha quando
> o servidor não conta corretamente (race, bypass de caminho, contador por conta
> em vez de recurso). A prova é **N+1** recurso/recurso além do permitido.

## Quando usar

- Limite de pastas/workspaces/projetos/membros/subscribers/domínios.
- Quota de upload, e-mail, API calls, créditos.
- Você vê `limit`, `quota`, `max`, `plan_limit`, contador.

## 1. Race no limite (mais comum)

Dust #3104355: limite 10 pastas; deletar 1 (9) e disparar criações simultâneas →
11+. SingleStore #3226838/#3221185: workspaces/subscribers. Ver
`business-race-condition`.

```bash
# deletar 1 -> 9, disparar N CreateFolder simultâneos -> >10
```

## 2. Contador por conta em vez de recurso

- Limite "por conta" contornado com **segunda conta**/org (não é race).
- Limite de membros contado por convite, mas o aceite não incrementa.
- Limite de API contado por endpoint, não por recurso.

## 3. Bypass de caminho/feature

- Lovable #3591764: papel "read access" sem plano Pro (gate por papel, não por
  plano).
- PortSwigger #2461737: comprar +1 licença estendia a expiração da existente.
- Nextcloud #997070: sem rate limit de e-mail de confirmação → mass mailing.

## 4. Limite de saldo/uso (negativo)

Bykea #2868164: aceitar corridas com **saldo negativo** burlando a restrição do
plano Bronze. Teste se o servidor permite operar abaixo do mínimo.

## 5. Confirmar

| Prova | Como |
|---|---|
| N+1 recurso | criar além do limite |
| contador | segunda conta/org |
| gate | papel/feature sem plano |
| saldo | operar abaixo do mínimo |

## Evidência mínima (`record_finding`)

- `limite` documentado + o endpoint + payload.
- `evidence`: contagem final (N+1) ou recurso além do permitido; IDs criados.
- `control_evidence`: N requests sequenciais respeitando o limite.
- `impact`: qual limite foi burlado e o efeito (custo, abuso).

## Cobertura (`record_coverage`)

- `race` — simultaneidade?
- `contador` — por conta vs recurso?
- `gate` — papel/plano?
- `saldo` — abaixo do mínimo?
- `impacto` — recurso/limite.

## Falsos positivos e kill signals

- Limite aplicado corretamente (N+1 rejeitado).
- "Bypass" usando **outra conta** que já tem o limite próprio (não é bypass).
- Recursos extras inutilizáveis/removidos.
- Contador no cache, corrigido no backend.
- Limite é soft (aviso) por design.

## Orçamento e parada

- Prove N+1 com poucas requisições; não encha o storage.
- Reverta recursos criados (delete os extras).
- Se o limite é aplicado no backend, registre e siga.
