---
title: Access Control — Detecção, dois atores e mapa de papéis
tags: [access, acl, deteccao, dois-atores, rbac, roles, permissoes, metodologia, bac]
upstream: hexbrainai.com (classe ACL), core-bug-bounty.md, idor/idor-deteccao-e-metodologia.md
---

# Access Control — detecção, dois atores e mapa de papéis

> Regra de ouro: **falha de controle de acesso é provada quando uma identidade faz
> algo que seu papel NÃO permite** — ler o dado de outro, executar ação de admin,
> assumir outro tenant. Um `403` que vira `200` não basta: você precisa mostrar
> **o que** a ação indevida produziu.

## Quando usar

- Primeiro passo de qualquer caçada de ACL (`--focus access`).
- O produto tem **papéis** (owner/admin/member/analyst/readonly), **times/orgs**,
  **convites**, **SSO**, **tokens**, **endpoints admin**.
- Antes de escolher a técnica: o **tipo de fronteira** decide a skill
  (`access-escalacao-de-privilegios-rbac`, `access-bola-e-idor-objeto`,
  `access-bfla-funcoes-e-endpoints`, `access-multi-tenant-e-organizacao`,
  `access-oauth-e-sso-flows`, `access-email-verification-e-sso`,
  `access-password-reset-e-recuperacao`, `access-token-jwt-e-sessao`,
  `access-provisioning-saml-e-tokens-de-app`, `access-mobile-e-componentes-exportados`,
  `access-websocket-e-bypass-de-controles`).

## 1. Mapa de papéis e fronteiras (antes de atacar)

Monte a matriz: **quem** pode fazer **o quê** em **qual objeto**.

| Fronteira | Pergunta |
|---|---|
| horizontal | mesmo papel, outro usuário — posso ler/alterar o dele? |
| vertical | papel menor executando ação de papel maior? |
| tenant | outra organização/workspace? |
| função | endpoint admin/staff chamável por usuário comum? |
| identidade | posso me passar por outro (SSO, reset, token)? |

Anote papéis observáveis: `owner`, `admin`, `member`, `staff`, `analyst`,
`readonly`, `collaborator`, `partner`, `support`. Cada um é um **ator de teste**.

## 2. Dois (ou três) atores

Sem múltiplos atores você não distingue "funciona" de "é meu direito".

- **A** — atacante (papel baixo).
- **B** — vítima controlada (mesmo tenant ou outro).
- **C** — admin legítimo (para capturar a requisição "correta" de uma ação
  privilegiada e reproduzi-la com A).

Coloque em B um dado **único** (`vitima+acl@…`, nome exclusivo) para provar que o
que apareceu veio de B.

## 3. Capturar o "golden request"

Para funções privilegiadas, capture a requisição **legítima** (feita por C/admin)
e tente reproduzi-la com a sessão de A:

```http
# golden (admin)
PATCH /api/orgs/ORG/members/USER  {"role":"admin"}
# replay com A (member)
PATCH /api/orgs/ORG/members/A     {"role":"admin"}
```

Se A consegue elevar o próprio papel ou o de outro → falha vertical.

## 4. Onde as fronteiras costumam quebrar

- **RBAC auto-atribuído**: adicionar `permission=Admin` na própria edição
  (`access-escalacao-de-privilegios-rbac`).
- **Objeto sem checagem de dono**: ID na URL/body (`access-bola-e-idor-objeto`).
- **Função admin sem gate**: `/admin/*`, mutations privilegiadas
  (`access-bfla-funcoes-e-endpoints`).
- **Convite/colaborador auto-aprovado** (`access-multi-tenant-e-organizacao`).
- **Fluxo de identidade**: verificação de e-mail, reset, SSO, token
  (`access-email-verification-e-sso`, `access-password-reset-e-recuperacao`,
  `access-token-jwt-e-sessao`, `access-oauth-e-sso-flows`).
- **Provisionamento/SCIM/SAML**: e-mail controlado pelo atacante
  (`access-provisioning-saml-e-tokens-de-app`).
- **Cliente/mobile**: componentes exportados, deep link
  (`access-mobile-e-componentes-exportados`).
- **Controles de borda**: WebSocket sem Origin, IP allowlist via `X-Forwarded-For`
  (`access-websocket-e-bypass-de-controles`).

## 5. Confirmar antes de escalar

Ordem barata → cara:

1. **Leitura** indevida de um objeto/dado de B (prova mais limpa).
2. **Escrita** reversível em objeto de B, depois reverta.
3. **Ação privilegiada** (mudar papel, apagar, assumir conta) em conta
   controlada — nunca em terceiro.

## Evidência mínima (`record_finding`)

- `endpoint` + `method` + o campo de papel/identidade manipulado.
- `evidence`: resposta mostrando o efeito (dado de B, papel elevado, ação admin
  executada).
- `control_evidence`: a mesma ação com **o papel correto** de A (deve falhar) e a
  ação legítima de B/C (deve funcionar).
- `actors`: A, B, C e o papel de cada um.

## Cobertura (`record_coverage`)

- `mapa-papeis` — papéis e fronteiras mapeados?
- `horizontal` / `vertical` / `tenant` / `funcao` / `identidade` testados?
- `golden-request` — requisição privilegiada capturada?
- `negativos` — fronteiras que resistiram (também é resultado).

## Falsos positivos e kill signals

- A ação "indevida" é, na verdade, **permitida ao papel** de A.
- Você usou a sessão de B/C para executar (é o direito dele).
- `200` sem efeito (servidor ignorou o campo, usou a sessão).
- O objeto "de outro" é **público por design**.
- Diferença só de UI (botão escondido) mas o backend bloqueia → UI-only, não ACL.

## Orçamento e parada

- Mapeie papéis e capture a requisição "golden" antes de disparar tentativas.
- 2 ciclos sem diferença entre A e o papel correto → registre negativos e siga.
- Nunca faça escalonamento em conta real de terceiro; use B controlada.
