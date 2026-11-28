---
title: Access Control — Triagem, impacto e disciplina de PoC
tags: [access, acl, triagem, severidade, impacto, ato, bac, poc, cvss, evidencia]
upstream: hexbrainai.com (classe ACL), core-triage-validation.md, core-evidence-hygiene.md, core-report-writing.md
---

# Access Control — triagem, impacto e disciplina de PoC

> Controle de acesso é a classe que mais paga e a que mais sofre com **impacto
> exagerado**. Esta skill decide: é falha real? qual a fronteira? qual a
> severidade? como provar sem tocar terceiros?

## Quando usar

- Antes de escrever qualquer report de ACL.
- Quando você tem "acesso indevido" e precisa saber se é Low, High ou Critical.
- Para classificar escalação horizontal/vertical/tenant/identidade.

## 1. Gate de confirmação

1. Qual **fronteira** foi cruzada (horizontal/vertical/tenant/função/identidade)?
2. Qual **papel** tinha A e qual ação ele executou?
3. Existe **efeito** concreto (dado de B, ação admin, conta assumida)?
4. A prova usa **A** (não B/C) e **B controlada**?
5. Reproduz de forma **estável**?

Sem efeito (3) ou usando a sessão errada (4), não é achado.

## 2. Severidade por fronteira

| Fronteira | Exemplo | Severidade |
|---|---|---|
| Identidade → ATO | reset/SSO/token → conta de B | Critical |
| Vertical → admin | member vira admin, ação admin | Critical/High |
| Tenant → cross-org | dado/ação em outra org | High/Critical |
| Função (BFLA) | crédito ilimitado, CD keys, moderação | High |
| Horizontal (BOLA) leitura de PII | pedido/perfil de B | Medium/High |
| Bypass de restrição | 2FA/blacklist/allowlist | Medium |
| Borda (XFF/Origin) | rota "interna" | Medium |
| UI-only | botão escondido, backend bloqueia | não reportar |

## 3. O que eleva a severidade

- **Takeover** de conta/organização (não só leitura).
- **Escrita/exclusão** em dado de outro (integridade).
- **Escala** (todos os usuários/orgs) e **sem interação** (0-click).
- Acesso a **admin/segredos** que abrem RCE.
- Bypass de **MFA/2FA** ou de **verificação de identidade**.

## 4. Disciplina de PoC

- Sempre **dois atores** (A atacante, B vítima controlada).
- Prove **leitura** antes de **escrita**; reverta o que mudou.
- **Não** assuma conta real de terceiro; crie B sua.
- Não exfiltre em massa (um objeto/dado único basta).
- Redija PII/segredos (ver `core-evidence-hygiene.md`).

## 5. Título e impacto (fórmula)

```
<fronteira> em <endpoint/feature> permite <impacto>
```

Exemplos:

- "Escalação vertical em `/teams/{id}/groups` permite member virar admin e
  controlar a organização"
- "Bypass de verificação de e-mail + SSO permite assumir qualquer conta de loja"
- "BOLA em `/api/orders/{id}` permite ler pedidos e PII de qualquer usuário"
- "BFLA em `appCreditCreate` permite gerar créditos ilimitados"

Impacto: o que A **obtém/faz** na conta/objeto de B, não "poderia".

## 6. Cadeias (quando pontua mais)

```
email verification bypass → SSO merge → ATO
IDOR → token → sessão → ATO
member → admin → cross-tenant
convite auto-aprovado → collaborator → takeover de loja
```

Documente cada elo; o impacto é o final. Ver skills específicas.

## Evidência mínima (`record_finding`)

- `gate`: as 5 perguntas respondidas.
- `evidence`: efeito (dado de B, papel elevado, ação admin, login em B).
- `control_evidence`: A recebendo 403 no papel correto; ação legítima de C.
- `actors` + `severity` + `cvss` justificado.
- `cleanup`: papéis/objetos revertidos.

## Cobertura (`record_coverage`)

- `fronteira` — qual cruzou?
- `efeito` — concreto e demonstrado?
- `atores` — A e B controlada?
- `higiene` — PII redigida?
- `cleanup` — revertido?

## Falsos positivos e kill signals

- Ação permitida ao papel de A.
- `200` sem efeito (campo cosmético).
- Objeto público por design.
- UI-only (backend bloqueia).
- Você usou a sessão de B para executar.
- "Takeover" sem login efetivo na conta de B.

## Orçamento e parada

- Gate antes de escrever: economiza N/A.
- Sem efeito demonstrado, rebaixe para observação e siga.
- Prove o mínimo (um objeto/dado); não amplie o dano.
