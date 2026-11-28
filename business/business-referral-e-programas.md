---
title: Business Logic — Referral, convites e programas de recompensa
tags: [business, referral, convite, programa, recompensa, cashback, bonus, abuso, multi-conta]
upstream: hexbrainai.com (HackerOne #511044 Zomato referral, #999789 HackerOne invites, #334205 HackerOne invites, #1408782 Zomato wallet, #759247 Reverb gift)
---

# Business Logic — referral, convites e programas de recompensa

> Programas de referral/recompensa pagam por ação. Falham quando a ação é
> **auto-atribuível**, o convite é reusável, ou a recompensa não checa
> elegibilidade — o atacante gera recompensa com contas próprias.

## Quando usar

- Referral, "indique e ganhe", convite com bônus, cashback, programa de pontos.
- Você vê `referral_code`, `invite_id`, `bonus`, `reward`, `credit`.
- Fluxos de convite/aceite com recompensa.

## 1. Auto-referral / contas próprias

Zomato #511044: Gold grátis + referral → +1 mês por cada referência com **contas
fake**. Teste: convide a si mesmo/conta própria e veja se a recompensa é creditada.

## 2. Convite reusável / reivindicável por outro

- HackerOne #999789: novas invites sem sair do programa.
- HackerOne #334205: colher convites privados via leave + fast-track.
- Aceitar convite destinado a outro (ver `access-multi-tenant-e-organizacao`).

## 3. Recompensa sem checagem de elegibilidade

- Bônus creditado antes da condição (ex.: antes do depósito mínimo).
- Recompensa por ação que o próprio atacante controla (auto-pagamento).
- Cashback sem limite/anti-abuso.

## 4. Wallet/referral encadeado

Zomato #1408782 + referral: top-up arbitrário + referral multiplicava o ganho.
Combine primitivos para escalar (ver `business-credito-e-saldo`).

## 5. Confirmar

| Prova | Como |
|---|---|
| auto-referral | recompensa creditada por conta própria |
| reuso | mesmo convite 2+ vezes |
| elegibilidade | bônus sem a condição |
| multi-conta | N contas → N recompensas |

## Evidência mínima (`record_finding`)

- `fluxo` + o código/convite + a recompensa.
- `evidence`: extrato mostrando a recompensa creditada indevidamente (com IDs).
- `control_evidence`: um referral legítimo (outra pessoa) creditando uma vez.
- `impact`: valor concreto (R$, meses grátis, pontos).

## Cobertura (`record_coverage`)

- `auto` — auto-referral?
- `reuso` — convite reusável?
- `elegibilidade` — condição pulada?
- `multi-conta` — N recompensas?
- `impacto` — valor.

## Falsos positivos e kill signals

- Anti-abuso bloqueia auto-referral (mesmo device/IP/cartão).
- Recompensa só após condição real (depósito/compra).
- Convite de uso único e vinculado ao destinatário.
- Bônus é promoção legítima.
- Recompensa em **pontos** não conversíveis (impacto baixo).

## Orçamento e parada

- Prove com 2 contas controladas; não crie fazenda de contas.
- A prova é o extrato com recompensa indevida; reverta se possível.
- Se há anti-abuso robusto, registre e siga.
