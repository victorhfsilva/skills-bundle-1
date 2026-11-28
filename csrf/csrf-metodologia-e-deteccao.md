---
title: CSRF — Metodologia, detecção e fuzzing de ações de estado
tags: [csrf, metodologia, deteccao, state-changing, poc, same-site, triagem, fuzzing]
upstream: hexbrainai.com class=CSRF (HackerOne #1010522, #790061, #1483327, #2041007, #3230359, #157993)
---

# CSRF — metodologia, detecção e fuzzing de ações de estado

> CSRF não é "um formulário sem token". É **uma ação de estado que o navegador
> executa com o cookie da vítima, a partir de outra origem, sem prova de
> intenção**. Antes de qualquer payload, mapeie o que muda estado e **qual**
> mecanismo (se algum) protege.

## Quando usar

- Primeiro passo de qualquer caçada de CSRF (`--focus csrf`).
- Sempre que houver ação autenticada que altera dados (perfil, e-mail, senha,
  pagamento, convite, integração, exclusão).
- Antes de escolher a técnica: o mecanismo de defesa decide a skill
  (`csrf-token-e-bypass`, `csrf-samesite-e-cookies`, `csrf-origin-e-referer`,
  `csrf-json-e-api`, `csrf-oauth-e-sso`, `csrf-websocket-e-mobile`).

## 1. Inventariar ações de estado (o alvo do CSRF)

Liste endpoints que **mudam** algo, não leituras:

| Categoria | Exemplos |
|---|---|
| Conta | trocar e-mail/senha, adicionar telefone, desativar 2FA, mudar username |
| Segurança | perguntas de segurança, sessões, API tokens, e-mail de recuperação |
| Social | seguir, convidar, aceitar convite, conectar conta (Google/Facebook/Twitch) |
| Dinheiro | conectar PayPal, mudar cartão, assinar trial, resgatar gift |
| Admin | pausar/retomar runner, criar app, gerar token, instalar tema |
| Integração | Slack/Jira/GitHub/OAuth connect, webhook |
| Destrutivo | apagar conta, deletar álbum/pet/nota, revogar token |

Fonte: o **bundle JS** (rotas + métodos), o HAR do uso normal, e o fuzzing abaixo.

## 2. Fuzzing para descobrir ações de estado

O objetivo é achar endpoints que respondem a POST/PUT/PATCH/DELETE **sem**
token/Origin. Faça com sessão autenticada de **conta de teste**.

```bash
# métodos e status por rota (procure 200/204 em POST sem token)
ffuf -u "https://ALVO/FUZZ" -w api-endpoints.txt -X POST \
     -H "Cookie: $COOKIE" -H "Content-Type: application/json" -d '{}' \
     -mc 200,201,204 -fs 0

# troca de método: GET onde a UI usa POST (muitas falhas estão no GET)
for m in GET POST PUT PATCH DELETE; do
  curl -s -o /dev/null -w "$m %{http_code}\n" -X $m \
    -b "$COOKIE" "https://ALVO/api/v1/user/email?email=a@b.c"
done
```

Sinais de endpoint "state-changing" sem proteção: retorna 200/204 mesmo **sem**
`X-CSRF-Token`/`Origin`; aceita `Content-Type: text/plain`; responde a GET.

## 3. Identificar o mecanismo de defesa

Para cada ação, observe o request legítimo e teste removendo/alterando:

| Mecanismo | Como aparece | Skill |
|---|---|---|
| Token (form/header) | `csrf_token`, `authenticity_token`, `X-CSRF-Token` | `csrf-token-e-bypass` |
| Origin/Referer | header checado (ou ausente) | `csrf-origin-e-referer` |
| SameSite | `Set-Cookie: ... SameSite=Lax/Strict/None` | `csrf-samesite-e-cookies` |
| Header customizado | exige `X-Requested-With`/`application/json` | `csrf-json-e-api` |
| `state` (OAuth) | `state=` no fluxo | `csrf-oauth-e-sso` |
| Origin no WebSocket | checado no upgrade | `csrf-websocket-e-mobile` |

Se **nenhum** aparece → candidato direto a CSRF.

## 4. PoC mínimo e o par controle

CSRF é provado por **par diferencial**: a ação executa a partir de outra origem
**com** o cookie da vítima, e **não** executa sem ele / com token válido.

```html
<!-- PoC auto-submit, hospedado em outra origem -->
<form action="https://ALVO/account/email" method="POST" id="f">
  <input name="email" value="attacker@evil.test">
</form>
<script>document.getElementById('f').submit()</script>
```

- Abra o PoC em um navegador logado como a **vítima de teste**.
- Verifique no servidor (perfil) que o e-mail mudou.
- Controle: mesma request **sem** cookie → 401/redirect login (prova que o cookie
  é o que autoriza).

## 5. Pré-requisitos que decidem a exploração

- **SameSite**: `Lax` bloqueia POST cross-site, mas **não** GET de navegação
  (top-level). `None` libera tudo. Sibling subdomínio enfraquece `Lax`.
- **Método**: GET com efeito colateral é o caso mais fácil (link/imagem).
- **Content-Type**: forms só enviam `urlencoded`/`multipart`/`text/plain` — JSON
  exige bypass (`csrf-json-e-api`).
- **Interação**: alguns CSRF exigem 1 clique (botão) ou hover; declare isso.

## 6. Triagem: quando é CSRF de verdade

| Situação | Veredito |
|---|---|
| Ação de estado executa cross-site com cookie, sem token | **CSRF confirmado** |
| Token presente e validado, sem bypass | não é achado |
| Ação só de leitura (GET que não muda nada) | não é CSRF |
| Requer que a vítima cole um token que só ela tem | não é CSRF (é XSS/IDOR) |
| Self-CSRF (só afeta a própria conta) | baixo/informativo |
| CSRF + consequência (ATO, pagamento, 2FA off) | **Alto/Crítico** |

> Impacto é o que paga: conecte a ação a **ATO**, fraude, desativação de 2FA ou
> exclusão de dados (`csrf-cache-e-encadeamento`).

## Evidência mínima (`record_finding`)

- `endpoint` + método + parâmetros exatos.
- `evidence`: a request cross-origin que **alterou** o estado (resposta 200/302
  + estado novo no perfil), com o `Origin`/`Referer` de outra origem.
- `control_evidence`: a mesma request **sem** cookie (401/redirect) ou **com**
  token válido (aceita), provando que a falha é a ausência de proteção.
- `confidence`: `high` com execução em navegador; `medium` se só por HTTP (sem
  browser, declare a limitação).

## Cobertura (`record_coverage`)

- `acoes-estado` — endpoints que mudam estado inventariados?
- `mecanismo` — token/Origin/SameSite/header/state identificado?
- `poc` — PoC cross-origin executado?
- `controle` — request sem cookie/token falha?
- `impacto` — consequência (ATO/fraude/2FA) demonstrada?

## Falsos positivos e kill signals

- Endpoint exige token válido e rejeita sem ele → sem CSRF (tente bypass na
  skill de token).
- `SameSite=Strict` + POST cross-site → bloqueado pelo navegador.
- "CSRF" em endpoint que só retorna dados (sem efeito) → não é CSRF.
- Ação que exige senha atual (step-up) → sem impacto prático.
- Requer `Origin` do próprio site e o app valida corretamente → sem achado.

## Orçamento e parada

- Inventariar ações + identificar mecanismo é barato; faça antes de payloads.
- Prove **uma** ação de alto impacto de ponta a ponta; não gere PoC para 20
  endpoints de leitura.
- Sem browser, registre `medium` + limitação; não escreva "executou" sem prova.
