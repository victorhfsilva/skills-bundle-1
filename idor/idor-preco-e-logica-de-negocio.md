---
title: IDOR de preço e lógica de negócio
tags: [idor, preco, price, checkout, pedido, order, assinatura, trial, fare, coupon, logica]
upstream: hexbrainai.com (HackerOne #1403176 Acronis, #1328278 Stripe, #1808719 LinkedIn, #2861888 Bykea, #391092 Yelp, #2495989 MercadoLibre, #544329 X, #1323406 Affirm)
---

# IDOR de preço e lógica de negócio

> Quando o "objeto" é um **pedido, preço, plano ou reserva**, o IDOR deixa de ser
> vazamento e vira **perda financeira**. O sinal: o cliente envia um ID/valor que
> o servidor deveria derivar do catálogo, mas confia no que veio do usuário.

## Quando usar

- Fluxos de checkout, carrinho, assinatura, plano, trial, reserva, corrida,
  cotação, fatura.
- Você vê `price`, `amount`, `plan_id`, `price_id`, `checkout_ari`, `trip_id`,
  `fare`, `coupon`, `order_id` no corpo.
- O front envia um ID de "preço/plano" que poderia ser de outro usuário/época.

## 1. Trocar o ID de preço/plano por um mais barato

Acronis #1403176: manipulação do `price` no checkout reduzia o preço do produto.

```http
POST /checkout
{"product_id": "PRO", "price_id": "PRECO_BARATO", "quantity": 1}
```

Se o backend usa o `price_id`/`amount` do corpo sem revalidar contra o catálogo,
você paga menos. Teste trocar por: preço de outro produto, preço antigo, `0`,
valor negativo.

## 2. Referência a preço/assinatura de outro usuário

Stripe #1328278: comprar usando um **preço arquivado** por meio de um payment
link, porque faltava validar que tanto o link quanto o preço estavam **ativos**.
O ID do preço antigo ainda era aceito.

Teste:

- use `price_id`/`plan_id` **arquivado/legado** (de uma versão anterior);
- use `checkout_ari`/`session_id` de outro pedido (Affirm #1323406 trocava o
  `checkout_ari` e recebia o pedido inteiro de outro cliente);
- reutilize um `coupon`/promo de outro escopo.

## 3. Trial / assinatura por IDOR

LinkedIn #1808719: manipular o preço do Premium para assinar com grande desconto
(ou reutilizar trial). O padrão: o cliente envia o `plan_id`/`price_id` e o
servidor aplica sem checar elegibilidade (já usou trial? é o preço vigente?).

## 4. Corrida/reserva: forçar ou aumentar tarifa

Bykea #2861888: `GET /v1/config?trip_id=XXX` + `PUT /v1/bidding` sem checagem de
autorização → aumento da tarifa oferecida ao passageiro / manipulação da corrida.
A vítima ainda podia cancelar, mas a falta de checagem no backend é o IDOR.

## 5. Cancelar/alterar pedido de outro usuário

MercadoLibre #2495989: atacante cancelava **vendas de outros vendedores**. O ID
do pedido/venda era o eixo; faltava checar dono. X/MoPub #544329: `orderKeys` de
outros usuários vazavam estatísticas privadas de pedidos.

## 6. Impacto financeiro como prova

Para lógica de negócio, a prova é o **valor final**:

| Prova | Como registrar |
|---|---|
| Preço reduzido | recibo/response mostrando total < esperado |
| Pedido de outro | response com itens/endereço de B |
| Cancelamento | venda de B muda de estado |
| Tarifa alterada | valor da corrida de B muda |

Sempre **reverta** o que for possível e não finalize compras reais de terceiros.

## Evidência mínima (`record_finding`)

- `flow`: checkout/assinatura/reserva e onde o ID/valor é aceito.
- `evidence`: requisição com o ID/valor manipulado + response/recibo com o total
  incorreto (ou o pedido de B).
- `control_evidence`: o mesmo fluxo com o valor legítimo (total correto).
- `impact`: quantia/efeito concreto (ex.: "preço caiu de R$462 para R$10").

## Cobertura (`record_coverage`)

- `price-id` — troca de preço/plano aceita?
- `arquivado` — preço/link legado ainda válido?
- `checkout-ref` — `checkout_ari`/`session` de outro pedido?
- `trial` — elegibilidade de trial burlada?
- `cancel/alter` — pedido/reserva de B afetado?

## Falsos positivos e kill signals

- O backend revalida o preço no servidor (total não muda) → seguro.
- Preço "barato" é promoção **legítima** vigente.
- O `checkout_ari` de outro pedido retorna erro/expira.
- Alteração só no **carrinho local**, sem efeito na cobrança.
- Diferença de centavos por arredondamento (não é manipulação).

## Orçamento e parada

- Prove com um item controlado e barato; não finalize compras reais de terceiros.
- Se o total é recalculado no backend, registre `price-id: não` e passe adiante.
- Reverta cancelamentos/assinaturas feitos em contas controladas.
