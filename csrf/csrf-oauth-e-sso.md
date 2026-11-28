---
title: CSRF — OAuth, SSO, login CSRF e account linking
tags: [csrf, oauth, sso, login-csrf, state, account-linking, relaystate, null-byte, integration]
upstream: hexbrainai.com class=CSRF (HackerOne #1727221, #1046630, #1923672, #850022, #170552, #215381, #463330, #442901)
---

# CSRF — OAuth, SSO, login CSRF e account linking

> O fluxo OAuth/SSO tem vários pontos de estado: `state`, `RelayState`,
> `redirect_uri`, o callback de linking. Falha de CSRF aqui não é "mudar um
> e-mail" — é **vincular a conta do atacante à vítima** (ou vice-versa) → ATO.

## Quando usar

- Botões "Login com Google/GitHub/Facebook/Twitch/Slack".
- Fluxos de **conectar conta** / "link account" / integrações.
- SSO corporativo (SAML `RelayState`, OIDC `state`).
- Login (login CSRF força a vítima a entrar na conta do atacante).

## 1. Login CSRF (forçar login na conta do atacante)

Se o login aceita um `csrf`/`state` fraco, o atacante força a vítima a
autenticar na **conta dele**; depois a vítima age (salva dados, cartão) dentro da
conta do atacante. Caso #834366 (HackerOne login CSRF).

Teste: um form que faz POST no login do alvo com as credenciais do atacante e
sem token válido; se autentica, é login CSRF.

## 2. Account linking CSRF → ATO

Caso #463330 (Rockstar): "Account Takeover using Linked Accounts due to lack of
CSRF". Fluxo: vítima tem conta local; app permite vincular Google/Facebook; sem
CSRF, o atacante vincula **a conta social dele** à conta da vítima e depois loga
por ela.

Caso #442901 (Khan Academy): conta criada via Google/Facebook sem senha; CSRF no
endpoint de **definir senha** → atacante define a senha.

Caso #538800: ATO por mudança de e-mail via CSRF.

## 3. `state` ausente, previsível ou manipulável

- **Ausente**: OAuth sem `state` → CSRF direto (o callback aceita `code` de
  outra sessão).
- **Estático/reutilizável**: capturado e reusado.
- **Null byte** (#1046630, Streamlabs): `state` com `%00` contorna a validação;
  o `code` do atacante é vinculado à vítima.
- **`state` do atacante** (#1727221, Tray/HackerOne): `state`/`csrf` do início do
  fluxo não era validado no callback; o atacante inicia o fluxo, copia a URL de
  `oauth2/auth`, envia à vítima, e a conta da vítima é vinculada à do atacante.

```
https://alvo.integration-authentication.com/oauth2/auth/<id>?csrf=...&session=...
→ vítima clica → vincula a integração à conta do atacante
```

## 4. `RelayState` / SAML (SSO)

Caso #1923672 (GitLab): validação insuficiente de URL no `RelayState` do SAML →
ATO. Teste `RelayState` apontando para domínio do atacante (open redirect) ou
reuso do assertion.

## 5. Integrações de terceiros (Slack/Jira/GitHub/Tray)

Caso #170552 (HackerOne/Slack): setup de integração sem CSRF no início do fluxo;
`state` só protege se **você** confia no provedor. Se o terceiro tem XSS/login
CSRF/clickjacking, o atacante controla o fluxo e conecta **a conta dele** à
vítima. Teste o endpoint de início (`/auth/slack`) sem token.

## 6. OAuth authorization endpoint (CSRF no authorize)

Caso #215381 (Periscope web) e #850022 (37signals launchpad): o endpoint
`/oauth/authorize` executa a autorização sem CSRF → o atacante faz a vítima
autorizar o app dele. Teste um `GET` direto ao `authorize` com `client_id` do
atacante.

## 7. Deeplink de OAuth (mobile)

Caso #583987/#805073 (Periscope Android/iOS): deeplink executa a ação (follow)
sem confirmação. Ver `csrf-websocket-e-mobile`.

## Evidência mínima (`record_finding`)

- `evidence`: o fluxo cross-site (URL/página) e o **estado final** (conta
  vinculada, senha definida, login como atacante) comprovado na conta de teste.
- `control_evidence`: o mesmo fluxo **com** `state` válido rejeitado quando
  alterado, provando que a falha é a validação ausente.
- `confidence`: `high` com ATO/vinculação observada; `medium` se só o início do
  fluxo aceita request sem token.

## Cobertura (`record_coverage`)

- `state` — ausente/previsível/null byte?
- `callback` — aceita `code` de outra sessão?
- `linking` — vincular conta sem CSRF?
- `login-csrf` — forçar login na conta do atacante?
- `relaystate` — SAML sem validação?

## Falsos positivos e kill signals

- `state` forte, único por sessão e validado no callback → sem CSRF.
- Callback exige `code` de uso único já consumido → sem replay.
- Fluxo de linking exige reautenticação/senha atual → impacto baixo.
- Integração que só conecta conta **do próprio** usuário logado → self, baixo.
- `RelayState` validado contra allowlist → sem bypass.

## Orçamento e parada

- Foque no fluxo de **linking** (maior impacto): inicie o fluxo, capture a URL,
  tente enviá-la a outra sessão.
- Prove **um** ATO/vinculação de ponta a ponta; não teste todos os provedores.
- Sem segundo usuário de teste, registre a limitação.
