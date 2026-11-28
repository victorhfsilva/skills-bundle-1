---
title: Business Logic — Pagamento, gateway e terceiros
tags: [business, pagamento, gateway, smart2pay, paypal, assinatura, webhook, callback, estado, mitm]
upstream: hexbrainai.com (HackerOne #1295844 Valve/Smart2Pay, #307239 Coinbase/PayPal, #162199 Uber dial, #574638 Uber paymentProfileUuid, #423467 Shopify PoS MiTM, #1408782 Zomato order)
---

# Business Logic — pagamento, gateway e terceiros

> A fronteira com o gateway (PayPal, Smart2Pay, adquirente) é onde o estado do
> pagamento e o estado do pedido podem divergir. Falha quando o app confia em
> parâmetro do cliente, não valida webhook, ou trata o retorno do gateway de forma
> insegura.

## Quando usar

- Checkout com gateway externo, webhook de pagamento, callback de sucesso/falha.
- Você vê `Amount`, `MerchantTransactionID`, `hash`, `status`, `paymentProfileUuid`.
- Fluxos de "pagar", "confirmar", "top-up".

## 1. Assinatura de campos do gateway (Smart2Pay #1295844)

A assinatura era `hash(ALL_FIELDS_NAMES_VALUES)`. Usando um e-mail especial
(`...amount100...`) o atacante **moveu campos** e reescreveu `Amount=2000` para
`Amount=2`, mantendo o hash válido → pagou $1 e creditou $2000.

Sinal: assinatura por concatenação de nome+valor na ordem. Teste mover/dividir
campos (`CustomerEmail=amount100` → `amount=100`) sem quebrar o hash.

## 2. Estado do gateway vs. ledger

Coinbase #307239: sacar do PayPal sem debitar o saldo (estado da transação mal
tratado). Uber #162199: falta de validação do tipo de pagamento → corrida grátis.
Zomato #1408782: top-up com valor arbitrário.

Teste: iniciar pagamento, cancelar/reenviar, verificar se o saldo/pedido reflete
o estado real do gateway.

## 3. Webhook/callback sem validação

```http
POST /webhook/payment {"status":"success","order_id":"...","amount":1}
```

Se o app aceita o callback sem verificar **assinatura**/origem, você "confirma"
um pagamento que não ocorreu. Teste reenviar/forjar o callback.

## 4. Parâmetro de perfil de pagamento (Uber #574638)

`paymentProfileUuid` com 3 chars extras → corrida "desaparece" (não cobra
passageiro, não paga motorista). Teste IDs de perfil/transação malformados.

## 5. MiTM de sessão PoS (Shopify #423467)

Interceptar a comunicação do terminal PoS → takeover das comunicações. Sinal:
canal sem TLS/pinning entre app e terminal.

## 6. Confirmar

| Prova | Como |
|---|---|
| assinatura | reescrever Amount mantendo hash |
| estado | saque sem débito / corrida grátis |
| webhook | forjar callback → pedido pago |
| perfil | corrida sem cobrança |

## Evidência mínima (`record_finding`)

- `fluxo` + o request (campos/assinatura/estado).
- `evidence`: pedido/saldo creditado sem pagamento correspondente; ou callback
  forjado aceito.
- `control_evidence`: o fluxo legítimo debitando/creditando corretamente; e o
  callback sem assinatura rejeitado num fluxo protegido.
- `impact`: valor concreto.

## Cobertura (`record_coverage`)

- `assinatura` — reescrita de campos?
- `estado` — gateway vs ledger?
- `webhook` — validação de assinatura?
- `perfil` — ID malformado?
- `mitm` — canal PoS?
- `impacto` — valor.

## Falsos positivos e kill signals

- Webhook valida assinatura/origem (forja rejeitada).
- Ledger concilia com o gateway (sem double payout).
- `Amount` validado no servidor (não confia no cliente).
- Corrida cancelada corretamente (cobra/paga).
- Diferença de centavos por arredondamento.

## Orçamento e parada

- Use gateway sandbox/ambiente de teste sempre que possível.
- A prova é o estado financeiro divergente; reverta.
- Nunca faça pagamento/saque real de terceiro.
