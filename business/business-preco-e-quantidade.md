---
title: Business Logic — Preço, quantidade e total
tags: [business, preco, quantidade, total, negativo, checkout, carrinho, order, manipulacao]
upstream: hexbrainai.com (HackerOne #771694 Semrush, #364843 Upserve, #403783 Zomato, #512968 Zomato, #614523 Zomato, #1295844 Valve/Smart2Pay, #1408782 Zomato wallet)
---

# Business Logic — preço, quantidade e total

> O cliente envia preço/quantidade/valor que o servidor **deveria** derivar do
> catálogo. Quando ele confia no que veio, o total cai ou fica negativo. A prova é
> o **valor cobrado** (recibo/response), não o carrinho.

## Quando usar

- Checkout, carrinho, marketplace, pedido, doação, wallet top-up.
- Você vê `price`, `amount`, `quantity`, `total`, `unit_price`, `plan_id` no corpo.
- O total é calculado no cliente e "confirmado" no servidor.

## 1. Quantidade negativa

Upserve #364843: incluir item com **quantidade negativa** reduzia o total (2
hambúrgueres + `-1` sobremesa). Zomato #403783: manipular quantidade → pagar
menos.

```json
{"items":[
  {"id":"burger","qty":2,"price":1200},
  {"id":"pudim","qty":-1,"price":900}
]}
```

Teste: `qty:-1`, `qty:0`, `qty:0.5`, `qty:999999`, quantidade como string/float.

## 2. Preço/amount no corpo

Semrush #771694: trocar os valores no JSON deixou 2 artigos por $20 (em vez de
$110) — `4*$40 - 2*$70 = $20`. Zomato #512968: manipular `amount` do pedido.

```json
{"amount": 2000, "items":[...]}   →  {"amount": 1, ...}
```

Teste: `price`, `amount`, `unit_price`, `discount`, `total` no corpo; veja se o
backend recalcula ou confia.

## 3. Ponto flutuante / decimais

- `price: 0.01` em vez de `1.00`.
- Quantidade fracionária (`0.001`) que arredonda o total.
- Overflow de inteiro / notação científica (`1e-3`).

## 4. Assinatura de gateway (Valve #1295844)

O total é assinado (`hash(ALL_FIELDS_NAMES_VALUES)`). O atacante usou um e-mail
especial (`...amount100...`) para **mover campos** e reescrever `Amount=2000`
para `Amount=2` mantendo a assinatura válida. Sinal: assinatura concatenada de
campos na ordem — mover campos pode alterar o significado sem quebrar o hash.
Ver `business-pagamento-e-terceiros`.

## 5. Wallet top-up com valor arbitrário

Zomato #1408782: adicionar até 10k à wallet pagando **valor arbitrário** (fluxo
de 2 passos: gerar order → pagar). Teste o passo de pagamento com valor menor que
o do order.

## 6. Confirmar

| Prova | Como |
|---|---|
| total menor | recibo/response com valor < esperado |
| total negativo | carrinho aceita total < 0 |
| top-up | saldo creditado > valor pago |

## Evidência mínima (`record_finding`)

- `fluxo` + o campo manipulado + payload.
- `evidence`: request com o valor manipulado **e** o recibo/response com o total
  incorreto (ou crédito acima do pago).
- `control_evidence`: o fluxo legítimo com o total correto.
- `impact`: valor concreto (ex.: "$110 → $20").

## Cobertura (`record_coverage`)

- `quantidade` — negativa/zero/float?
- `preco` — amount/price no corpo?
- `decimal` — 0.01/float/overflow?
- `gateway` — assinatura de campos?
- `top-up` — valor arbitrário?

## Falsos positivos e kill signals

- Backend **recalcula** o total (não muda).
- Promoção legítima vigente.
- Total só muda no carrinho local (cobrança correta).
- Diferença de centavos por arredondamento esperado.
- Item negativo rejeitado na validação.

## Orçamento e parada

- Prove com item barato/controlado; não finalize compra real de terceiro.
- Se o backend recalcula, registre `price: não` e siga.
- Reverta carrinhos/pedidos de teste ao final.
