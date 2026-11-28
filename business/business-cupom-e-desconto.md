---
title: Business Logic — Cupom, desconto e reuso
tags: [business, cupom, desconto, promo, fee-discount, reuso, stacking, frete, promo-code]
upstream: hexbrainai.com (HackerOne #1849626 Stripe fee discount, #3426839 AWS free shipping, #759247 Reverb gift card, #511044 Zomato Gold, #938021 Zomato wallet_id, #2131224 LinkedIn trial)
---

# Business Logic — cupom, desconto e reuso

> Cupom/desconto existe para ser usado **uma vez** sob **condições**. Falha
> quando o servidor não valida uso/limite/elegibilidade — o mesmo código reduz o
> preço repetidamente ou para sempre.

## Quando usar

- Cupom, promo code, fee discount, free shipping, gift card, voucher.
- "Aplicar desconto", "resgatar", "aceitar oferta", "ativar benefício".
- Você vê `coupon`, `promo_code`, `discount_id`, `offer_id`, `voucher`.

## 1. Reuso ilimitado

AWS #3426839: cupom de **frete grátis** validado só por "existe e está ativo" →
reuso em qualquer pedido, para sempre.

```http
POST /cart/apply-coupon {"code":"FREESHIP"}
# reaplicar em N pedidos → frete R$0 sempre
```

Teste: aplique o mesmo cupom em 2+ pedidos; resgate o voucher 2+ vezes.

## 2. Desconto de fee repetível (Stripe #1849626)

`/ajax/accept_fee_discount_offer` aceitava aceitar a **mesma** oferta de fee
discount várias vezes → desconto de fee infinito (~3% de perda por uso).

```http
POST /ajax/accept_fee_discount_offer {"offer_id":"fdo_..."}
```

Teste: reenviar o "aceitar oferta" sem que a oferta seja marcada como consumida.

## 3. Manipular o ID do benefício/plano

Zomato #511044: trocar `plan_id` por outro (e `amount=0`) ativava Zomato Gold de
graça. #938021: usar `wallet_id` de terceiro para pagar a assinatura.

```http
POST /subscribe {"plan_id":147, "amount":0}
```

Teste: enumerate `plan_id`/`offer_id`/`wallet_id` e veja se algum ativa sem
cobrança.

## 4. Gift card / crédito resgatado várias vezes

Reverb #759247: race condition no resgate de gift card → 7x o valor. Ver
`business-race-condition`.

## 5. Elegibilidade de trial/oferta (LinkedIn #2131224)

Assinatura de trial com preço `IDR0.00` mesmo em conta que já usou trial. Ver
`business-assinatura-e-trial`.

## 6. Confirmar

| Prova | Como |
|---|---|
| reuso | 2+ pedidos com desconto |
| fee | 2+ aceites da mesma oferta |
| plano | ativação com `amount=0` |
| gift | saldo creditado múltiplo |

## Evidência mínima (`record_finding`)

- `fluxo` + o código/ID + payload.
- `evidence`: recibo/response mostrando o desconto aplicado **2+ vezes** (ou
  ativação sem cobrança).
- `control_evidence`: o cupom/plano legítimo aplicando uma vez; e um código
  inválido rejeitado.
- `impact`: valor concreto (frete R$, % de fee, assinatura grátis).

## Cobertura (`record_coverage`)

- `reuso` — mesmo cupom 2+ vezes?
- `fee` — oferta re-aceita?
- `id` — `plan_id`/`wallet_id` manipulável?
- `stacking` — descontos acumulam?
- `impacto` — valor.

## Falsos positivos e kill signals

- Cupom marcado como usado após 1 aplicação.
- Backend recalcula e rejeita o segundo uso.
- "Desconto" é promoção legítima.
- `plan_id` inexistente retorna erro.
- Desconto só no carrinho local.

## Orçamento e parada

- Prove reuso com 2 pedidos controlados; não faça compras reais de terceiro.
- Se o cupom é single-use server-side, registre e siga.
- Documente o valor de perda por uso para o report.
