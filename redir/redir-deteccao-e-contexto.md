---
title: Open Redirect — Detecção, canário e mapa de contexto
tags: [redir, open-redirect, deteccao, contexto, parametro, location, 3xx, triagem]
upstream: hexbrainai.com class=REDIR (HackerOne #683298, #469803, #1788006, #380939, #503922, #101962)
---

# Open Redirect — detecção, canário e mapa de contexto

> Regra de ouro: **open redirect é provado por um `Location` (ou navegação) que
> sai da origem do alvo**, não por "o parâmetro aparece na resposta". Determine
> primeiro *qual parâmetro* vira destino e *como* (header, `<meta>`, JS, OAuth).

## Quando usar

- Primeiro passo de qualquer caçada de redirect (`--focus redir`).
- Sempre que um parâmetro contém URL, caminho, "voltar", "continuar", "next".
- Antes de escolher a técnica: o tipo de sink decide a skill
  (`redir-bypass-allowlist`, `redir-path-e-normalizacao`, `redir-host-header`,
  `redir-oauth-e-sso`, `redir-protocolos-e-deeplinks`).

## 1. Encontrar os parâmetros de destino

Lista de nomes que viram `Location`/navegação nos relatórios reais:

```
url  uri  link  goto  return  return_to  returnto  returnUrl  return_url
redirect  redirect_uri  redirect_url  redirect_to  rurl  dest  destination
next  continue  target  to  out  redir  callback  callback_url  fallback
checkout_url  prejoin_data  ref_url  host  domain_name  r  u  q  img  image
```

Procure também em:

- fluxos de **login/logout** (`?logout=`, `?return=`, `?next=` após autenticar);
- **OAuth/OIDC** (`redirect_uri`, `state`, `scope`);
- **pagamento/checkout**, **temas/preview**, **upload**, **convite por e-mail**;
- **headers**: `Host`, `X-Forwarded-Host`, `X-Forwarded-For`;
- **path** em si (`/https://...`, `//host`, `/..//host`);
- **deeplinks/mobile** (`intent://`, esquema custom).

## 2. Canário e par controle

Use um destino seu e único por parâmetro (para atribuir qual disparou):

```
canary = https://SEU-DOMINIO/r93471        (ou //SEU-DOMINIO/r93471)
```

Sempre envie um **par controle** benigno (ex.: `/home` ou `https://ALVO/`), para
provar que a diferença vem do seu valor, não do template.

## 3. Onde procurar a prova

| Sink | Como confirmar |
|---|---|
| `Location` (3xx) | `curl -sI` e ver `HTTP/* 30x` + `Location:` |
| `<meta http-equiv=refresh>` | corpo com `content="0;url=..."` |
| JS (`location=`, `location.href`, `location.replace`, `window.open`) | corpo/JS com seu destino |
| `<a href>`/botão "voltar/continuar" | HTML com seu destino no `href` |
| OAuth (`redirect_uri`) | `Location` para o `redirect_uri` após autorizar |
| `postMessage`/`setWindowLocation` | handler que navega (ver `redir-impacto-e-encadeamento`) |

```bash
# prova mínima: o alvo responde 3xx para fora?
curl -sI "https://ALVO/redirect?url=https://SEU-DOMINIO/r93471" | sed -n '1p;/^[Ll]ocation:/p'
```

## 4. Classificar o contexto

| O que você vê | Conclusão |
|---|---|
| `302` + `Location: https://SEU-DOMINIO` | open redirect server-side confirmado |
| `Location: /SEU-DOMINIO` (relativo) | não é redirect externo (resolve same-origin) |
| `Location` só com caminho interno (`/home`) | valida destino; tente bypass |
| corpo com `0;url=https://SEU-DOMINIO` | redirect via `<meta>` (HTML injection) |
| JS com `location='https://SEU-DOMINIO'` | redirect DOM/client-side |
| nada refletido | sem redirect nesse endpoint; teste outro parâmetro |

> **Diferença importante em relação a XSS:** o agente **consegue** provar open
> redirect por HTTP (status + `Location`). Execução **no navegador** (JS/meta,
> QR, deeplink) continua sendo verificação do operador.

## 5. Refletido × armazenado × client-side

- **Refletido**: o `Location` sai na mesma resposta.
- **Armazenado**: o destino é salvo (perfil, convite, tema, link de organização)
  e redireciona quando outro usuário clica — ver `redir-impacto-e-encadeamento`.
- **Client-side**: só o navegador navega (JS/`meta`/deeplink); sem browser, é
  hipótese com o trecho de código como evidência.

## Evidência mínima (`record_finding`)

- `endpoint` + `method` exatos, com o payload na URL/corpo/header.
- `evidence`: a resposta **literal** com status `30x` e `Location:` apontando
  para o seu domínio (ou o `<meta>`/JS com o destino).
- `control_evidence`: a mesma requisição com destino benigno (ex.: `/home`),
  mostrando que o `Location` normal fica no alvo.
- `confidence`: `high` com `Location` externo observado; `medium` se o redirect
  depende de JS/navegador que você não executou.

## Cobertura (`record_coverage`)

- `parametros` — quais nomes testados?
- `sink` — header / meta / JS / href / OAuth / deeplink?
- `controle` — destino benigno ficou no alvo?
- `armazenado` — reaparece em outro clique/página?
- `headers` — `Host`/`X-Forwarded-Host` testados?

## Falsos positivos e kill signals

- `Location` relativo (`/path`) ou same-origin → **não** é open redirect.
- Reflexo do valor no corpo, mas o `Location` é fixo → não é redirect.
- Redirect só para uma allowlist (e o destino externo é rejeitado) → sem achado;
  tente bypass (`redir-bypass-allowlist`).
- `javascript:` aceito é XSS, não open redirect (registre como XSS).
- 3xx para o **próprio** host com outro path → não é achado.

## Orçamento e parada

- Mapeie o sink antes de gastar requisições com payloads.
- 2 ciclos sem `Location` externo → consolide e passe para outro parâmetro.
- Registre os testes negativos: cobertura negativa também é resultado.
