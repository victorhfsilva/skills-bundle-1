---
title: Access Control — Bypass de verificação de e-mail e SSO
tags: [access, email-verification, sso, account-linking, shopify, sso-takeover, confirmacao, unverified]
upstream: hexbrainai.com (HackerOne #791775/#796808/#910300 Shopify, #2885269 Shopify Partners, #1551176 Reddit, #574962 Twitter, #617896 GitLab)
---

# Access Control — bypass de verificação de e-mail e SSO

> Verificação de e-mail prova que você controla o endereço. Quando ela é
> bypassada, o atacante **confirma um e-mail que não é seu** e, se a plataforma
> liga contas por e-mail (SSO/account-linking), assume a identidade — inclusive
> contas que **já existem**.

## Quando usar

- Fluxo de signup, troca de e-mail, convite, "confirme seu e-mail".
- A plataforma tem **SSO** / "juntar contas" / "integrar lojas" por e-mail.
- Você vê `confirmation`, `verify`, `email_change`, `token` em respostas.

## 1. Link de confirmação vai para o e-mail errado

Shopify #791775/#796808/#910300: o sistema enviava o link de confirmação do
**novo** e-mail para o e-mail **de cadastro** (do atacante). Assim o atacante
confirmava qualquer e-mail:

1. cadastre-se com `attacker@gmail.com`;
2. peça troca para `vitima@alvo.com`;
3. o link de confirmação chega em `attacker@gmail.com` (errado);
4. clique → `vitima@alvo.com` fica **confirmado** na conta do atacante.

#910300 (legacy): trocar o e-mail **antes** de receber a confirmação original,
via match-and-replace no Burp.

Teste: peça troca para e-mail alheio e veja **para qual caixa** o link vai.

## 2. De e-mail confirmado a SSO takeover

Com o e-mail da vítima "confirmado", o atacante usa o **SSO/account merge**:

```
Shopify: Profile → "você tem outras contas, integrar" → set master password
```

#791775/#796956: confirmar e-mail arbitrário + merge de contas = **takeover de
qualquer loja** sob aquele e-mail (e até com SSO, #796956). O elo crítico é a
ligação de contas por e-mail não verificado.

## 3. Convite sem verificação (Partners)

Shopify Partners #2885269: convite não exigia verificação do link; membro via o
e-mail do owner convidado, criava conta com ele e aceitava → owner. Ver
`access-multi-tenant-e-organizacao`.

## 4. OAuth/SSO confia em e-mail não verificado

GitLab #617896 (CVE-2019-5486): login Salesforce aceitava e-mail arbitrário do
IdP → signup com qualquer domínio, bypass de allowlist. Ver
`access-oauth-e-sso-flows`.

## 5. Outros vetores de "verificar e-mail alheio"

- Twitter #574962: fluxo de signup enviava o código de verificação para o e-mail
  **já logado** (do atacante) e o aplicava ao e-mail novo.
- Reddit #1551176: campo `email` extra no request marcava o e-mail como
  "verified" sem enviar código.

Teste: adicione `email`, `verified`, `email_verified` ao corpo de requests de
perfil/signup e veja se o backend aceita.

## 6. Confirmar o impacto

| Prova | Severidade |
|---|---|
| E-mail alheio confirmado na sua conta | High |
| + SSO/merge → conta de B assumida | Critical |
| Convite aceito como owner de B | High/Critical |
| Bypass de allowlist de domínio | High |

A prova final é **logar na conta de B** (controlada) após confirmar o e-mail dela.

## Evidência mínima (`record_finding`)

- `fluxo` + o passo onde a verificação é burlada.
- `evidence`: e-mail de B marcado `verified` na conta de A **e** o login/merge
  resultando na conta de B.
- `control_evidence`: o fluxo normal exigindo o clique na caixa de B.
- `chain`: confirmação → SSO/merge → acesso.

## Cobertura (`record_coverage`)

- `link-errado` — confirmação vai para caixa errada?
- `campo-extra` — `email_verified`/`verified` aceitos?
- `sso-merge` — ligação de contas por e-mail?
- `convite` — aceito sem verificação?
- `impacto` — conta de B assumida?

## Falsos positivos e kill signals

- Link de confirmação vai para a caixa **correta** (da vítima).
- E-mail confirmado mas **sem** SSO/merge → impacto limitado.
- `email_verified` aceito mas sobrescrito no backend.
- Convite exige clique no e-mail do convidado.
- Você confirmou um e-mail **seu**.

## Orçamento e parada

- Use sempre um e-mail de B **seu**/controlado; nunca assuma conta real.
- A prova final é o **login** na conta de B; sem isso, é bypass de verificação
  (High), não takeover (Critical).
- Se a plataforma não liga contas por e-mail, registre o limite de impacto.
