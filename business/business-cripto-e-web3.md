---
title: Business Logic — Cripto, Web3 e contratos
tags: [business, cripto, web3, eth, contrato, defi, interest, faucet, ledger, double-spend]
upstream: hexbrainai.com (HackerOne #300748 Coinbase ETH, #328526 Coinbase ETH contract, #672664 BlockDev DSR, #665798 BlockDev CDP+DSR, #1438052 Cosmos faucet, #470041 Mail.ru lootdog)
---

# Business Logic — cripto, Web3 e contratos

> Em Web3, a lógica econômica vive no contrato/ledger. Falha quando o crédito é
> aplicado sem o débito correspondente (estado inconsistente), quando um contrato
> reverte mas o off-chain credita, ou quando a lógica de interesse/faucet é
> explorável. A prova é o **saldo on/off-chain** com o delta.

## Quando usar

- Exchange/wallet com depósito/saque ETH/token, faucet, staking, DSR/CDP, DeFi.
- Contratos que recebem ETH/token de contratos externos.
- Pontes entre on-chain e o ledger interno (crédito de depósito).

## 1. Crédito sem débito (execução revertida)

Coinbase #300748: enviar ETH de um contrato que **falha no último passo** →
crédito aplicado mesmo com a transação revertida (o ETH nunca saiu do contrato).
#328526: erros no handling de contrato ETH.

Padrão: o serviço credita com base em um evento/log antes de confirmar a
finalização on-chain. Teste depósito via contrato que reverte após emitir evento.

## 2. Lógica de interesse/staking

- BlockDev #672664: ganhar juros DSR **após** `flow` (sacar collateral mantendo o
  interesse) → lucro indevido.
- #665798: juros DAI grátis via CDP+DSR na mesma tx.

Teste: sequência de operações que mantém o benefício após remover o principal.

## 3. Faucet / crédito com limite

Cosmos #1438052: `coins_max` burlado com requests concorrentes (race). Ver
`business-race-condition`.

## 4. Item duplicado / economia interna

Mail.ru #470041: duplicar itens (lootdog) e vendê-los. Padrão: item creditado
duas vezes (race/estado) e vendável por moeda real.

## 5. Confirmar

| Prova | Como |
|---|---|
| crédito fantasma | saldo on-chain +X sem débito |
| interesse | juros mantidos após remover principal |
| faucet | saldo > limite |
| item | item duplicado vendável |

## Evidência mínima (`record_finding`)

- `fluxo` + a sequência de transações/operações.
- `evidence`: saldo antes/depois (on/off-chain) com o delta; hashes/IDs.
- `control_evidence`: uma operação legítima debitando/creditando corretamente.
- `impact`: valor concreto (ETH/tokens).

## Cobertura (`record_coverage`)

- `credito-fantasma` — sem débito?
- `interesse` — lucro após remover principal?
- `faucet` — limite burlado?
- `item` — duplicação vendável?
- `impacto` — valor.

## Falsos positivos e kill signals

- Crédito só após confirmação on-chain (revert não credita).
- Interesse proporcional ao principal mantido.
- Faucet respeita o limite.
- Item duplicado não vendável/removido.
- Diferença por taxa/gas esperada.

## Orçamento e parada

- Use testnet/valores mínimos; não mova fundos reais de terceiros.
- A prova é o delta de saldo; documente a sequência exata.
- Se o serviço confirma on-chain antes de creditar, registre `protegido`.
