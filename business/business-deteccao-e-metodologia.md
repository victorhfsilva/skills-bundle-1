---
title: Business Logic — Detecção, modelo de negócio e atores
tags: [business, logic, deteccao, modelo, atores, invariantes, metodologia, impacto]
upstream: hexbrainai.com (classe LOGIC), core-bug-bounty.md, core-triage-validation.md
---

# Business Logic — detecção, modelo de negócio e atores

> Regra de ouro: **falha de lógica é provada por um efeito econômico/de negócio
> concreto** — dinheiro criado, desconto aplicado, limite burlado, item de graça.
> Não existe "erro de lógica" sem uma **invariante de negócio violada** que você
> demonstrou.

## Quando usar

- Primeiro passo de qualquer caçada de lógica (`--focus business`).
- Fluxos de preço, cupom, assinatura, crédito, transferência, limite, convite,
  verificação, referência.
- Antes de escolher a técnica: o **invariante** decide a skill
  (`business-preco-e-quantidade`, `business-cupom-e-desconto`,
  `business-credito-e-saldo`, `business-assinatura-e-trial`,
  `business-race-condition`, `business-limites-e-quotas`,
  `business-pagamento-e-terceiros`, `business-verificacao-e-etapas`,
  `business-referral-e-programas`, `business-cripto-e-web3`).

## 1. Modelar o negócio (antes de atacar)

Escreva as **invariantes** que o sistema deve manter. Cada uma é um alvo:

| Invariante | Exemplo |
|---|---|
| preço = catálogo × quantidade | não posso pagar menos que o preço |
| cupom de uso único | não posso reusar/acumular |
| saldo ≥ 0 e só aumenta com pagamento | não posso criar dinheiro |
| trial uma vez por conta | não posso renovar infinito |
| limite N por plano | não posso exceder N |
| verificação obrigatória antes de ação | não posso pular etapa |
| transferência debita e credita uma vez | não posso duplicar |

Se você não sabe a invariante, não sabe o que testar.

## 2. Atores e estado

- **A** — atacante (sua conta).
- **B** — segunda conta/org controlada (para transferências/race).
- Registre **estado antes/depois** (saldo, pedido, créditos, limite) — a prova é o
  delta.

## 3. Onde a lógica quebra (mapa)

| Sinal | Skill |
|---|---|
| preço/quantidade no corpo | `business-preco-e-quantidade` |
| cupom/promo/desconto | `business-cupom-e-desconto` |
| saldo/crédito/wallet/payout | `business-credito-e-saldo` |
| plano/trial/assinatura | `business-assinatura-e-trial` |
| duas requisições simultâneas | `business-race-condition` |
| limite/quota/contagem | `business-limites-e-quotas` |
| gateway/terceiro (PayPal, Smart2Pay) | `business-pagamento-e-terceiros` |
| etapa de verificação/aprovação | `business-verificacao-e-etapas` |
| referral/convite/recompensa | `business-referral-e-programas` |
| ETH/contrato/token | `business-cripto-e-web3` |

## 4. Confirmar o impacto

Ordem barata → cara:

1. **Preço/desconto**: o total cobrado cai (recibo/response).
2. **Saldo/crédito**: o delta aparece no extrato (sem pagamento).
3. **Limite**: você cria N+1 itens.
4. **Duplicação (race)**: 2 execuções para 1 recurso.

Sempre **reverta** o que for possível e **não finalize** compras/transferências
reais de terceiros.

## Evidência mínima (`record_finding`)

- `fluxo` + a invariante violada + o request manipulado.
- `evidence`: estado antes/depois (total, saldo, contagem) com o delta.
- `control_evidence`: o fluxo legítimo mantendo a invariante.
- `impact`: valor concreto (R$, %, créditos) — não "poderia".

## Cobertura (`record_coverage`)

- `invariantes` — quais mapeadas?
- `manipulacao` — preço/cupom/saldo/limite/etapa?
- `delta` — efeito medido?
- `negativos` — invariantes que resistiram.

## Falsos positivos e kill signals

- O "desconto" é promoção **legítima** vigente.
- O backend recalcula o preço (total não muda).
- Delta só no **carrinho local**, sem efeito na cobrança.
- Diferença de centavos por arredondamento.
- "Limite burlado" mas os itens extras são inutilizáveis.

## Orçamento e parada

- Modele as invariantes antes de disparar payloads.
- 2 ciclos sem delta econômico → registre negativos e passe adiante.
- Nunca finalize compra/transferência real de terceiro; use ambiente controlado.
