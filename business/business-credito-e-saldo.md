---
title: Business Logic — Crédito, saldo, wallet e payout
tags: [business, credito, saldo, wallet, payout, double-payout, extrato, transferencia, dinheiro]
upstream: hexbrainai.com (HackerOne #307239 Coinbase double payout, #300748 Coinbase ETH, #751347 Mail.ru driver balance, #1408782 Zomato wallet, #974892 Helium credits, #574638 Uber paymentProfileUuid)
---

# Business Logic — crédito, saldo, wallet e payout

> Saldo é dinheiro. Falha quando o atacante **credita sem pagar**, **saca duas
> vezes**, **transfere sem debitar**, ou **manipula o estado da transação**. A
> prova é o **extrato/saldo** com o delta, não o "sucesso" da API.

## Quando usar

- Wallet, saldo, créditos, payout, withdrawal, transferência, cashback.
- Você vê `balance`, `amount`, `credits`, `payout_id`, `transaction_id`.
- Fluxos de depósito/saque/transferência entre contas.

## 1. Double payout / saque duplicado

Coinbase #307239: estado da transação PayPal mal tratado → sacar do PayPal **sem
debitar** o saldo. Padrão: a transação é marcada concluída no gateway mas não no
ledger (ou vice-versa).

Teste: iniciar saque e, no meio, reenviar/cancelar/duplicar o passo de confirmação;
verifique se o saldo é debitado **uma** vez.

## 2. Crédito sem pagamento (top-up arbitrário)

Zomato #1408782: adicionar até 10k à wallet pagando **valor arbitrário** (fluxo
gerar order → pagar). Helium #974892: race de transferência → créditos extras.

Teste: no fluxo de depósito, pague menos que o order ou reenvie o "confirmar
pagamento".

## 3. Transferência sem debitar (race)

Helium #974892: transferir data credits entre orgs com Turbo Intruder → saldo
creditado sem débito. Ver `business-race-condition`.

## 4. Balanço manipulado por estado inconsistente

Mail.ru #751347: "Driver balance increasing" — estado do motorista incrementado
indevidamente. Uber #574638: `paymentProfileUuid` com 3 chars extras → corrida
"desaparece", passageiro não paga, motorista não recebe (fraude).

## 5. ETH / contrato (Coinbase #300748)

Enviar ETH de um contrato que falha no último passo → crédito aplicado mesmo com
execução revertida. Ver `business-cripto-e-web3`.

## 6. Confirmar

| Prova | Como |
|---|---|
| double payout | 2 saques para 1 débito |
| top-up | saldo +X pagando Y<X |
| transfer | B recebe sem A debitar |
| estado | saldo incrementa sem transação |

## Evidência mínima (`record_finding`)

- `fluxo` + os requests (depósito/saque/transferência).
- `evidence`: extrato/saldo antes e depois com o delta; IDs das transações.
- `control_evidence`: uma transferência legítima debitando e creditando uma vez.
- `impact`: valor concreto (R$, créditos, ETH).

## Cobertura (`record_coverage`)

- `double-payout` — saque duplicado?
- `top-up` — crédito sem pagamento?
- `transfer` — sem débito?
- `estado` — incremento indevido?
- `impacto` — valor.

## Falsos positivos e kill signals

- Saldo é debitado corretamente (uma vez).
- Transação revertida pelo ledger.
- "Crédito" é bônus/promoção legítima.
- Delta só no cache/UI, sem efeito no backend.
- Saque bloqueado por saldo insuficiente.

## Orçamento e parada

- Use **contas controladas** (A e B) e valores pequenos.
- A prova é o extrato com delta; reverta transferências de teste.
- Nunca saque/transfira valor real de terceiro.
