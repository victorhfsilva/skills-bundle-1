---
title: Business Logic — Assinatura, plano e trial
tags: [business, assinatura, plano, trial, premium, subscription, bypass, plan_id, upgrade]
upstream: hexbrainai.com (HackerOne #511044 Zomato Gold, #2131224 LinkedIn, #1029027 Imgur avatar, #3183520 pixiv ads, #3591764 Lovable role, #925757 NordVPN)
---

# Business Logic — assinatura, plano e trial

> Assinatura é acesso condicionado a pagamento/plano. Falha quando o cliente
> escolhe `plan_id`/`price`/`trial`, ou quando a checagem de plano é feita só na
> UI. A prova é o **recurso premium acessível** sem o pagamento.

## Quando usar

- Planos (free/pro/premium), trial, upgrade, add-ons, features gated.
- Você vê `plan_id`, `price_id`, `subscription`, `trial`, `is_premium`.
- A UI esconde features; a API pode não checar.

## 1. `plan_id` / `price` manipulável

Zomato #511044: trocar `plan_id` + `amount=0` ativava Gold grátis. LinkedIn
#2131224: trial a `IDR0.00` em conta que já usou trial.

```http
POST /subscribe {"plan_id":147, "amount":0}
```

Teste: enumerate `plan_id`, `amount=0`, `price_id` arquivado (ver
`business-preco-e-quantidade`).

## 2. Bypass por espaço/normalização (Imgur #1029027)

`avatar_id: " subscription/spooktober-pumpkin"` (espaço na frente) → o check por
nome falhava mas o `TRIM` aplicava o avatar pago. Sinal: validação por string
antes de normalizar.

Teste: espaço, unicode, case, trailing chars, null byte no ID de recurso premium.

## 3. Feature gated sem checagem no backend

pixiv #3183520: usuário não-premium desativava ads na versão JP. Lovable #3591764:
papel "read access" sem plano Pro. NordVPN #925757: SmartDNS grátis.

Teste: chame o endpoint da feature premium com conta free; veja se funciona.

## 4. Upgrade/downgrade inconsistente

- Upgrade sem cobrança (o passo de pagamento é pulado).
- Downgrade mantém o benefício.
- Trial reativável trocando e-mail/plano.

## 5. Confirmar

| Prova | Como |
|---|---|
| plano | feature premium acessível sem pagar |
| trial | 2º trial ativado |
| normalização | recurso pago via ID malformado |
| gate | endpoint premium responde a conta free |

## Evidência mínima (`record_finding`)

- `fluxo` + `plan_id`/payload.
- `evidence`: recurso premium acessível (feature, avatar, ads off) **sem** o
  pagamento/plano.
- `control_evidence`: conta free **sem** o bypass recebendo 403/limitação.
- `impact`: qual benefício/valor.

## Cobertura (`record_coverage`)

- `plan_id` — manipulável?
- `trial` — reativável?
- `normalizacao` — espaço/unicode?
- `gate` — feature checada no backend?
- `impacto` — benefício.

## Falsos positivos e kill signals

- Feature premium retorna 403 para conta free.
- `plan_id` validado contra o catálogo e cobrança aplicada.
- "Trial" é promoção legítima.
- Avatar/ID normalizado **antes** do check.
- Benefício só na UI (não persiste).

## Orçamento e parada

- Teste o endpoint da feature premium com conta free primeiro.
- Prove o benefício real (feature usável), não só o status `premium`.
- Reverta upgrades de teste.
