---
title: Business Logic — Race condition e TOCTOU
tags: [business, race-condition, toctou, concorrencia, turbo-intruder, single-packet, double-spend, limite]
upstream: hexbrainai.com (HackerOne #759247 Reverb gift card, #1438052 Cosmos faucet, #2110030 WorldID, #3104355 Dust folders, #3226838 SingleStore, #974892 Helium, #429026 HackerOne retest, #2598548 HackerOne 2FA)
---

# Business Logic — race condition e TOCTOU

> TOCTOU: o servidor **verifica** o estado e **age** depois; entre os dois, outra
> requisição muda o estado. A prova é **N execuções para 1 recurso** (resgatar,
> criar, transferir) ou o limite excedido.

## Quando usar

- Resgatar cupom/gift card, transferir crédito, criar recurso limitado, ativar
  verificação.
- Qualquer endpoint **não idempotente** que muda estado com base em um check.
- Você vê contador/limite/saldo/saldo-gift.

## 1. Técnica: enviar requisições simultâneas

```bash
# Turbo Intruder (Burp) - race.py: dispara N requests no mesmo instante
# ou single-packet attack (HTTP/2) para máxima simultaneidade
```

Regra: as requisições devem chegar **juntas**. Rate limit/latência matam a race.

## 2. Gift card / cupom resgatado N vezes

Reverb #759247: resgatar o mesmo gift card com Turbo Intruder → 7x o valor.

```
POST /redeem {"code":"GIFT"}   x50 simultâneos -> saldo 7x
```

## 3. Faucet / crédito duplicado

Cosmos #1438052: `coins_max=11`, mas 50 requests concorrentes → 30 tokens. Helium
#974892: transferência concorrente → créditos extras.

## 4. Limite de recurso burlado

- Dust #3104355: limite de 10 pastas → criar 11+ com requests simultâneos.
- SingleStore #3226838/#3221185: limite de workspaces/subscribers burlado.

```bash
# deletar 1 (fica 9) e disparar N criações simultâneas -> >10
```

## 5. Verificação/2FA burlada por race

WorldID #2110030: limite de verificações não sincronizado. HackerOne #2598548: 2FA
bypass via race. #429026: retest duplicava pagamento.

## 6. Confirmar

| Prova | Como |
|---|---|
| gift/cupom | saldo N× o valor |
| faucet | saldo > `coins_max` |
| limite | N+1 recursos criados |
| verificação | 2+ sucessos para 1 nullifier |
| pagamento | 2 créditos para 1 débito |

## Evidência mínima (`record_finding`)

- `endpoint` + número de requests simultâneos + a técnica (Turbo/single-packet).
- `evidence`: estado final com o delta (saldo N×, N+1 pastas) e os IDs duplicados.
- `control_evidence`: as mesmas N requests **sequenciais** respeitando o limite.
- `impact`: valor/limite concreto.

## Cobertura (`record_coverage`)

- `tecnica` — simultaneidade garantida?
- `gift/cupom` — resgate múltiplo?
- `limite` — N+1?
- `verificacao` — 2FA/limite burlado?
- `impacto` — delta.

## Falsos positivos e kill signals

- Requisições não foram simultâneas (sequenciais respeitam o limite).
- Servidor idempotente (lock/transação) → 1 efeito.
- Rate limit impede a janela.
- Delta só no cache.
- O "N+1" foi criado em **contas diferentes** (não é race).

## Orçamento e parada

- Garanta simultaneidade (Turbo Intruder/single-packet), não um `for` sequencial.
- Prove com poucas requisições; não faça DoS.
- Use recursos/valores controlados; reverta o que criar.
