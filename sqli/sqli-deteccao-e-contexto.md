---
title: SQLi — Detecção, contexto e prova de injeção
tags: [sqli, deteccao, contexto, quote, error-based, boolean, time-based, oob, canario]
upstream: hexbrainai.com (classe SQLI), core-bug-bounty.md, core-security-arsenal.md
---

# SQLi — detecção, contexto e prova de injeção

> Regra de ouro: **SQLi é provada por uma diferença que só a injeção explica** —
> erro de sintaxe que desaparece ao fechar a aspa, atraso de `sleep`, ou dado
> extraído. "A aspa quebrou a página" é o começo, não a prova.

## Quando usar

- Primeiro passo de qualquer caçada de SQLi (`--focus sqli`).
- Qualquer parâmetro que alimenta query: path, query, body, JSON, **header**
  (`User-Agent`, `Referer`, cookie), GraphQL arg, campo de filtro/ordenação.
- Antes de escolher a técnica: o **tipo de prova** decide a skill
  (`sqli-error-e-union`, `sqli-blind-boolean-e-time`, `sqli-header-e-cookie`,
  `sqli-waf-e-bypass`, `sqli-segunda-ordem-e-orm`, `sqli-graphql-e-nosql`,
  `sqli-stacked-e-rce`, `sqli-triage-e-impacto`).

## 1. Canário e contexto

Use um canário único e teste **aspas** para descobrir o contexto:

```
'      "      ')      ")      `      ')--
```

| Resposta | Contexto provável |
|---|---|
| erro de sintaxe que **desaparece** com aspa fechada | string literal (`'...'`) |
| erro que **persiste** | numérico ou escape ativo |
| sem erro, mas comportamento muda | pode ser blind |
| erro de ORM (Django/SQLAlchemy) | injeção via ORM/param |

Caso clássico (Starbucks #531051): `<MainAccount>123456'</MainAccount>` gerou
erro; `&apos;` (XML-encoded) também — o parser decodificava antes do SQL.

## 2. Tipos de prova (ordem barata → cara)

1. **Error-based**: force erro que revela versão/tabela.
   ```sql
   ' AND EXTRACTVALUE(1,CONCAT(0x7e,VERSION()))-- -
   ```
2. **Union**: descubra colunas e extraia em uma resposta.
   ```sql
   ' UNION SELECT 1,2,@@VERSION-- -
   ```
3. **Boolean-based**: `' AND 1=1-- -` vs `' AND 1=2-- -` mudam a resposta.
4. **Time-based**: `' AND SLEEP(5)-- -` / `PG_SLEEP(5)` / `WAITFOR DELAY '0:0:5'`.
5. **OOB**: DNS/HTTP callback (ver `sqli-blind-boolean-e-time`).

## 3. Confirmar o dialeto

| Sinal | Dialeto |
|---|---|
| `@@VERSION`, `SLEEP()`, `#` | MySQL/MariaDB |
| `PG_SLEEP()`, `||`, `$$` | PostgreSQL |
| `WAITFOR DELAY`, `@@VERSION`, `+` | MSSQL |
| `dbms_pipe`, `UTL_HTTP`, `--` | Oracle |
| erro `SQLite`/`no such table` | SQLite |

Intensivo de DB #1046084: `union select 1,2,@@VERSION#` → `10.1.32-MariaDB`.

## 4. Confirmar antes de escalar

Ordem: erro → boolean → time → union → extração. Só então escale para
dados/RCE.

## Evidência mínima (`record_finding`)

- `endpoint` + `param` + payload exato.
- `evidence`: para error/union, trecho literal com versão/tabela; para blind,
  baseline vs. injetado (tempo/boolean) com a diferença.
- `control_evidence`: o mesmo param com valor benigno (sem injeção).
- `confidence`: `high` com dado extraído; `medium` se só time-based.

## Cobertura (`record_coverage`)

- `contexto` — string/numérico/header/JSON?
- `erro` — error-based funciona?
- `boolean` — 1=1 vs 1=2 muda?
- `time` — sleep reproduzível?
- `union` — colunas/extração?

## Falsos positivos e kill signals

- Erro de sintaxe genérico (WAF/validação) que **não** muda com aspa fechada.
- Atraso de `sleep` que é só timeout de rede (repita 2–3x).
- Diferença de resposta por cache/A-B, não por SQL.
- `500` sem mudança semântica.
- Parâmetro sanitizado/parametrizado (aspa é escapada e não quebra).

## Orçamento e parada

- Descubra contexto com aspas antes de payloads pesados.
- Uma prova por tipo; não dispare sqlmap em massa sem confirmar.
- Registre testes negativos: contexto/encoding cobertos.
