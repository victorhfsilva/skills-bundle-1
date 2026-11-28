---
title: Access Control — BFLA (função/endpoint privilegiado)
tags: [access, bfla, funcao, admin, endpoint, moderacao, status, bypass, embedded-submission, 2fa]
upstream: hexbrainai.com (HackerOne #418767 HackerOne embedded, #1861487 inDrive, #1257428 Shopify credits, #391217 Valve CD keys, #683957 Mail.ru admin, #1457471 Shopify referrals)
---

# Access Control — BFLA (função/endpoint privilegiado)

> Broken Function Level Authorization: o **papel baixo chama uma função de
> admin/staff**. Diferente de BOLA (objeto), aqui o alvo é a **função** — e o
> efeito é executar o que só admin poderia.

## Quando usar

- Existem endpoints `admin`, `internal`, `staff`, `moderation`, `billing`,
  mutations privilegiadas.
- A UI esconde o botão, mas a rota existe.
- Há fluxo com etapa de aprovação/moderação (status `MODERATION` → `ACTIVE`).

## 1. Chamar a função privilegiada com papel baixo

Capture a requisição "golden" de C (admin) e reproduza com A (member):

```http
# admin cria crédito de aplicação
POST /admin/api/appCreditCreate  {"amount":1000}
# replay com A
POST /admin/api/appCreditCreate  {"amount":1000}
```

Shopify #1257428: `appCreditCreate` gerava **créditos ilimitados** sem checagem.
Valve #391217: acessar `/partnercdkeys/assignkeys/` obtinha **CD keys de qualquer
jogo**. Mail.ru #683957: parar o redirect em `/admin/*` bypassava auth → upload
malicioso (RCE).

## 2. Bypass de etapa de aprovação/moderação

inDrive #1861487: `UpdateVacancyStatus` aceitava `status:"ACTIVE"` direto,
pulando a moderação → publicar vaga sem aprovação.

```json
{"operationName":"UpdateVacancyStatus","variables":{"vacancyId":"ID","status":"ACTIVE"}}
```

Sempre teste **forçar o estado final** de um fluxo (ACTIVE/APPROVED/PUBLISHED/
PAID) em vez de passar pela etapa intermediária.

## 3. Rotas admin "escondidas" (UI-only)

- `/admin/...`, `/internal/...`, `/staff/...`, `/_admin`.
- Bypass de auth por **redirect/rewrite**: parar o redirect (Mail.ru #683957) ou
  `X-Original-URL`/`X-Rewrite-URL` (ver `waf-bypass`).
- Forçar URL direta que a UI nunca expõe.

```http
GET /admin/users/ID_DE_B HTTP/1.1
Cookie: session=SESSAO_A
```

## 4. Bypass de restrições do programa (embedded form)

HackerOne #418767: o **embedded submission form** permitia bypass de requisitos
do programa (2FA obrigatório, blacklist de repórter, rate limit). Formulários
alternativos costumam não aplicar as mesmas regras do fluxo principal.

Teste: cada "canal alternativo" (form embedded, API, mobile, widget) contra as
mesmas restrições do canal principal.

## 5. Referrals / features de baixo privilégio

Shopify #1457471: usuário sem privilégio criava **referrals** acessando a URL
direta (`/partner_leads/pos`) em vez do painel bloqueado. Padrão: a feature é
escondida, mas o endpoint de submit não checa papel.

## 6. Confirmar o efeito

| Função | Prova |
|---|---|
| crédito/reembolso | saldo/crédito criado |
| CD keys/licenças | chave de outro jogo/produto retornada |
| moderação | item publicado sem aprovação |
| admin action | efeito em usuário/objeto (ex.: B alterado) |
| embedded form | restrição (2FA/blacklist) contornada |

## Evidência mínima (`record_finding`)

- `endpoint`/mutation privilegiada + papel de A.
- `evidence`: o efeito (crédito criado, item publicado, chave retornada, B
  alterado).
- `control_evidence`: A recebendo 403 na mesma rota **quando o gate funciona**
  (ex.: UI/rota protegida) e a execução legítima por C.
- `restricao`: qual regra foi burlada (2FA, moderação, blacklist).

## Cobertura (`record_coverage`)

- `funcao-admin` — endpoint privilegiado chamável por A?
- `estado-final` — status ACTIVE/APPROVED forçado?
- `rota-escondida` — `/admin`/`internal` direta?
- `canal-alternativo` — embedded/mobile/API sem as mesmas regras?
- `efeito` — ação privilegiada confirmada?

## Falsos positivos e kill signals

- Rota admin retorna 403/redirect mesmo com A.
- Efeito só na própria conta (não é função privilegiada).
- "Crédito" criado mas não utilizável/estornado.
- Bypass só de UI (botão visível) sem execução no backend.
- O canal alternativo **aplica** as mesmas restrições.

## Orçamento e parada

- Capture a requisição "golden" de admin antes de tentar.
- Prove o efeito real (saldo, publicação, chave); 200 sozinho não basta.
- Reverta créditos/publicações feitos em ambiente controlado.
