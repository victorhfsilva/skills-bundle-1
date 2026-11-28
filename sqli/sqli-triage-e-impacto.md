---
title: SQLi — Triagem, impacto e disciplina de PoC
tags: [sqli, triagem, severidade, impacto, poc, cvss, evidencia, pii, dados]
upstream: hexbrainai.com (classe SQLI), core-triage-validation.md, core-evidence-hygiene.md, core-report-writing.md
---

# SQLi — triagem, impacto e disciplina de PoC

> SQLi varia de "erro de sintaxe" a "dump do banco de RH da empresa". Esta skill
> decide: é injeção real? qual o impacto? qual a severidade? como provar sem
> exfiltrar dados de terceiros?

## Quando usar

- Antes de escrever qualquer report de SQLi.
- Quando você tem "a aspa quebrou" ou "sleep de 5s" e precisa decidir se vale.
- Para classificar severidade por dado alcançado.

## 1. Gate de confirmação

1. A diferença (erro/atraso/dado) é **atribuível** à injeção (baseline controla)?
2. É **reproduzível** (2ª tentativa)?
3. O efeito é **SQL** (não WAF/cache/reflexão)?
4. Você sabe o **dialeto** e o **contexto**?
5. A prova extrai **algo** (versão, tabela) ou só quebra a página?

Sem (1)-(3), é ruído. Sem (5), é injeção não confirmada.

## 2. Severidade por impacto

| Impacto | Severidade |
|---|---|
| RCE via xp_cmdshell/COPY/OUTFILE | Critical |
| Dump de PII/credenciais de usuários | Critical |
| Auth bypass (NoSQLi/ORM) | Critical |
| Leitura de dados de negócio | High |
| Blind confirmado (sem extração demonstrada) | Medium/High |
| Erro de sintaxe sem extração | Low/Medium (não reportar como dump) |
| WAF frouxo sem efeito | não reportar |

## 3. Disciplina de PoC

- Extraia o **mínimo**: versão + 1 tabela/coluna que prove acesso.
- **Não** dumpe a base inteira nem PII de terceiros.
- Redija credenciais/PII reais (ver `core-evidence-hygiene.md`).
- Use `LIMIT 1`; pare assim que provar.
- Para blind, mostre a **medição** (baseline vs. sleep) sem extrair tudo.

## 4. Título e impacto (fórmula)

```
SQLi [não autenticado] em <endpoint> (<param>) permite <impacto>
```

Exemplos:

- "SQLi time-based no header `User-Agent` permite extrair a base de dados"
- "Union-based SQLi em `/commenthistory/{id}` permite dump de credenciais"
- "SQLi via GraphQL `embedded_submission_form_uuid` permite acesso ao banco"
- "NoSQLi em `access_token[$ne]` permite bypass de autenticação e ATO"

Impacto: o que o banco expõe (usuários, credenciais, financeiro).

## 5. Cadeias

```
SQLi → xp_cmdshell → RCE
SQLi → credencial → painel admin
NoSQLi → auth bypass → ATO
SQLi + deserialization → RCE
```

Documente cada elo.

## Evidência mínima (`record_finding`)

- `gate`: as 5 perguntas respondidas.
- `evidence`: baseline vs. injetado; extração mínima (versão/tabela).
- `control_evidence`: param benigno sem efeito.
- `severity` + `cvss` pelo dado alcançado.
- `cleanup`: nenhum dado de terceiro exfiltrado/armazenado.

## Cobertura (`record_coverage`)

- `contexto` — string/numérico/header/ORM?
- `prova` — erro/boolean/time/union?
- `extracao` — versão/tabela?
- `impacto` — PII/RCE/bypass?
- `higiene` — dados redigidos?

## Falsos positivos e kill signals

- Erro de sintaxe que **não** muda com aspa fechada (WAF/validação).
- Atraso de timeout de rede (não escala com sleep).
- Valor "extraído" é eco do payload (reflexão).
- WAF `403` interpretado como "injeção".
- Backend parametrizado (aspa escapada, sem efeito).

## Orçamento e parada

- Gate antes de escrever: economiza N/A.
- Prove o mínimo; não dumpe a base.
- Se o efeito não é SQL, rebaixe e siga.
