---
title: Open Redirect — Impacto, encadeamento e falsos "sem impacto"
tags: [redir, open-redirect, impacto, phishing, token, tabnabbing, opener, link-hijacking, chain]
upstream: hexbrainai.com class=REDIR (HackerOne #683298, #3972760, #1159398, #179568, #3721519, #1166766, #111968, #299403)
---

# Open Redirect — impacto, encadeamento e falsos "sem impacto"

> Muitos programas excluem "open redirect sem impacto". A skill é mostrar o
> impacto: vazamento de token, bypass de controle de segurança, phishing de alta
> credibilidade, tabnabbing, link hijacking, ou encadeamento com XSS/CSRF. Sem
> impacto demonstrado, o relatório cai.

## Quando usar

- Redirect confirmado e você precisa elevar a severidade.
- O programa diz "open redirect não é aceito" — mostre o controle que ele fura.
- Você quer encadear com XSS, OAuth, CSRF, cache ou app desktop.

## 1. Vazamento de token/sessão

O impacto mais forte: o redirect carrega `code`/`token`/`access_token`.

- OAuth `redirect_uri` → `code`/`token` (ver `redir-oauth-e-sso`).
- `identity?r=protocol://...` → `access_token` para protocolo/app
  (#1178239/#1327742).
- `checkout_url`/`return_to` pós-login → sessão em domínio do atacante.

Prove o recebimento no seu listener (redija o token). Se o token dá acesso à
API, mostre uma chamada autenticada na conta de teste.

## 2. Bypass de controle de segurança (o argumento "tem impacto")

O redirect **derrota um controle que existe de propósito**:

- **Allowlist de SSO**: payload same-origin passa na allowlist e redireciona
  para fora (#3933198).
- **Allowlist do app desktop**: "URL é do app.hey.com" ⇒ seguro abrir na janela;
  um open redirect same-origin quebra isso e carrega conteúdo do atacante numa
  `BrowserWindow` sem barra de endereço (#3972760). A prova: o servidor de
  destino registra `HEY/1.3.6 Chrome/... Electron/...` (o app carregou).
- **Interstitial/warning**: bypass do aviso de "saindo do site" (#111968) — o
  usuário não vê o interstitial.
- **Link filter**: fullwidth dot `。` bypassa o filtro de links (#291750).

Esse é o caminho para não ser fechado como "sem impacto": nomeie o controle
defeituoso e prove que o redirect o contorna.

## 3. Phishing de alta credibilidade

- Link com hostname **do alvo** (`wordpress.org/...`) e destino controlado —
  a vítima foi treinada a checar o domínio e ele está correto.
- Redirect **pós-login**: a vítima já está autenticada, o que torna o pedido de
  "re-autenticação" crível.
- Janela/app sem barra de endereço (desktop/mobile) → não há como ver o destino.

Combine: link do alvo + destino externo + tela de login falsa. Prove com página
de teste e conta de teste, nunca com usuário real.

## 4. Tabnabbing e `window.opener`

Links externos abertos com `target=_blank` **sem** `rel=noopener` permitem que a
página do atacante troque a aba original:

```js
// na página do atacante
if (window.opener) window.opener.location = 'https://evil.test/fake-login';
```

Casos: HackerOne "new link opening method" (#1159398), Open-Xchange
(#179568/#537840). O impacto é phishing na aba legítima (agora no domínio do
alvo). Verifique `rel`/`noopener` nos links externos e no fluxo de redirect.

## 5. Link hijacking / dangling domain

Um domínio/subdomínio na allowlist (ou um link social no perfil) que **expirou
ou está registrável** vira atacante:

- Streamlabs: `dragynslair.live` na allowlist, disponível por US$3, recebia o
  `access_token` (#1327742).
- Liberapay: conta do Twitter expirada linkada no perfil "verificado" →
  hijacking de link (#3721519).

Combine com subdomain takeover (skill do pacote de recon): domínio na allowlist
+ CNAME dangling = ATO.

## 6. Encadear com XSS / CSP / `<meta>`

- Redirect aceita `javascript:` → **XSS** (#683298).
- HTML injection permite quebrar `<meta>` e forçar redirect; `%00` bypassa o
  filtro de `http-equiv`:

```
query=0;url=https://evil.test"%20http-%00equiv="refresh"
```

Caso real (Streamlabs #978680). Se há CSP, o bypass pode vir de `frame-src`
permissivo (`*.firebaseapp.com`) → iframe do atacante → redirect/phishing
(Stripo #1166766).

## 7. Como escrever o impacto (evitar "sem impacto")

1. Nomeie o controle que o redirect **fura** (allowlist de SSO, guard de
   same-origin, interstitial, link filter).
2. Mostre o que vai **junto** (token/code) ou o que a vítima **vê** (domínio do
   alvo, janela sem barra).
3. Prove com conta de teste e listener; redija segredos.
4. Se for só phishing genérico, seja honesto: severidade baixa, a menos que haja
   o item 1 ou 2.

## Evidência mínima (`record_finding`)

- `evidence`: o `Location` externo **e** a prova do impacto (token recebido,
  log do app desktop, bypass do interstitial, janela aberta).
- `control_evidence`: fluxo legítimo (destino interno) mostrando o
  comportamento correto do controle.
- `impact`: controle furado + consequência (ATO, phishing credível, tabnabbing).

## Cobertura (`record_coverage`)

- `token` — credencial vai junto?
- `controle` — qual controle de segurança foi contornado?
- `tabnabbing` — `noopener` ausente?
- `dangling` — domínio da allowlist registrável/expirado?
- `chain` — encadeou com XSS/CSP/CSRF?

## Falsos positivos e kill signals

- Redirect externo sem token, sem controle furado, sem app → phishing genérico:
  severidade baixa; muitos programas rejeitam. Declare com honestidade.
- `window.opener` já `null` (modern browsers + `noopener` default) → sem
  tabnabbing.
- Domínio na allowlist **não** registrável e com HTTPS válido → sem hijacking.
- Interstitial exibido corretamente → sem bypass.

## Orçamento e parada

- Impacto é a etapa cara: escolha **uma** rota (token, controle, tabnabbing) e
  prove de ponta a ponta.
- Não exfiltre dados além do mínimo; não altere produção.
- Se o programa exclui open redirect e você não achou controle/token, registre a
  limitação em vez de forçar severidade.
