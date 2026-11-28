---
title: Business Logic — Triagem, impacto financeiro e disciplina de PoC
tags: [business, logic, triagem, severidade, impacto-financeiro, poc, cvss, evidencia, reverter]
upstream: hexbrainai.com (classe LOGIC), core-triage-validation.md, core-evidence-hygiene.md, core-report-writing.md
---

# Business Logic — triagem, impacto financeiro e disciplina de PoC

> Lógica é a classe onde o impacto é **dinheiro** — e onde PoC descuidada causa
> dano real. Esta skill decide: é falha real? qual o prejuízo? como provar com o
> mínimo de pegada?

## Quando usar

- Antes de escrever qualquer report de lógica.
- Quando você tem um "delta" (saldo/preço/limite) e precisa classificar.
- Para quantificar o impacto financeiro e provar sem comprar/transferir de
  verdade.

## 1. Gate de confirmação

1. Qual **invariante de negócio** foi violada?
2. Qual o **delta** concreto (valor, %, créditos, limite)?
3. O efeito é **reproduzível** e **persistente** (não só UI/cache)?
4. A prova usa **contas/valores controlados**?
5. Você **reverteu** o que criou?

Sem delta (2) ou com efeito só de UI (3), não é achado.

## 2. Severidade por impacto

| Efeito | Severidade |
|---|---|
| Criar dinheiro/crédito sem pagar, em escala | Critical |
| Double payout / saque duplicado | Critical |
| Preço a zero / item grátis em massa | Critical/High |
| Desconto/cupom reuso ilimitado | High |
| Assinatura premium grátis | High/Medium |
| Limite de recurso burlado (sem custo) | Medium |
| Race de verificação (2FA) | High |
| Item de graça pontual (baixo valor) | Medium |
| Diferença de centavos | Low/não reportar |

Quantifique: `perda = delta × frequência × alcance`. Um cupom reusável por todos
= perda em massa.

## 3. Disciplina de PoC (crítica)

- Use **valores mínimos** e **ambiente de teste/sandbox** quando houver.
- **Não** finalize compras/saques/transferências reais de terceiros.
- **Reverta** créditos/cupons/itens criados ao final.
- Documente o **delta** com extrato/recibo (antes/depois), IDs.
- Não faça "farm" de contas nem automação em massa.

## 4. Título e impacto (fórmula)

```
<falha> em <fluxo> permite <efeito econômico>
```

Exemplos:

- "Quantidade negativa no checkout permite reduzir o total do pedido"
- "Cupom de frete validado apenas por existência permite frete grátis ilimitado"
- "Race condition no resgate de gift card permite creditar N× o valor"
- "Assinatura de gateway concatenada permite reescrever Amount mantendo o hash"

Impacto: o **valor** e a **escala** (ex.: "US$ 600 por uso", "ilimitado").

## 5. Cadeias

```
preço zero → cupom → referral → multiplica o ganho
race → gift card → wallet → saque
bypass de verificação → conta premium → referral
```

Documente cada elo; o impacto é o valor final.

## Evidência mínima (`record_finding`)

- `gate`: as 5 perguntas respondidas.
- `evidence`: delta (total/saldo/limite) antes/depois + IDs.
- `control_evidence`: fluxo legítimo mantendo a invariante.
- `severity` + `cvss` + cálculo de perda.
- `cleanup`: o que foi revertido.

## Cobertura (`record_coverage`)

- `invariante` — qual violada?
- `delta` — medido?
- `persistente` — não é só UI?
- `revertido` — artefatos removidos?
- `perda` — quantificada?

## Falsos positivos e kill signals

- Delta só no carrinho local/cache.
- Promoção legítima vigente.
- Backend recalcula e corrige.
- Centavos por arredondamento.
- "Limite burlado" com recursos inutilizáveis.
- Efeito não reproduzível (aleatório/ambiental).

## Orçamento e parada

- Gate antes de escrever: economiza N/A e evita dano.
- Prove com valor mínimo; quantifique a perda no report.
- Reverta sempre; se não puder, documente a limitação.
