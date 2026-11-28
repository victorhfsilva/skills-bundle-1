---
title: Open Redirect — Protocolos customizados, deeplinks e clientes móveis
tags: [redir, open-redirect, protocol, deeplink, intent, webview, mobile, qr, custom-scheme]
upstream: hexbrainai.com class=REDIR (HackerOne #1178239, #1327742, #2555949, #1946534, #1579374, #683298)
---

# Open Redirect — protocolos customizados, deeplinks e clientes móveis

> Nem todo redirect passa por `http(s)`. Aplicativos aceitam **esquemas
> customizados** (`myapp://`, `protocol://`), `intent://` (Android) e deeplinks.
> Se o destino não é validado, o app abre conteúdo arbitrário — e, se o token
> for anexado, vira roubo de sessão.

## Quando usar

- Existe app mobile/desktop, "abrir no app", "voltar ao app", "login pelo app".
- A URL usa `intent://`, `scheme://`, `myapp://`, `custom://`.
- Há QR code, "abrir link", WebView que carrega uma URL de parâmetro.

## 1. Esquema customizado + token na URL (session takeover)

O endpoint de "identidade" anexa o `access_token` e redireciona para o protocolo
escolhido:

```
https://streamlabs.com/global/identity?popup=1&r=protocol://merch.streamlabs.com
```

Caso real (#1178239): qualquer app instalado que registre `protocol://` recebe o
link com o `access_token` → takeover. Um segundo relatório (#1327742) achou
domínios antigos **registráveis** na allowlist (`dragynslair.live`) que ainda
recebiam o token — combine protocol + dangling domain.

Regra: se o destino pode ser um protocolo arbitrário **ou** um domínio que o
atacante controla/toma, o token vaza.

## 2. `intent://` e WebView (Android)

Uma WebView exportada/browsable que carrega `URL` de um extra ou de um
`intent://` executa qualquer coisa:

```html
<a href="intent://app/feedback#Intent;scheme=myapp;package=com.alvo;S.URL=https://evil.test;end">abrir</a>
```

Caso real (DoD #2555949): `S.URL=javascript:...` → XSS na WebView e abertura de
qualquer `https://` (phishing/fake login). Teste:

- `S.URL=https://evil.test`
- `S.URL=javascript:alert(93471)` (XSS — registre como XSS)
- `adb shell am start -n PKG/Activity --es URL "https://evil.test"`

Verifique se a activity é **exported** e **browsable**.

## 3. Deeplink de mensagem/atalho (parse quebrado)

Deeplinks que montam HTML/`href` a partir de um parâmetro (`text`, `url`,
`next`) podem ser quebrados com `<`, `<<`, `</x>`, `\x` → injeção/redirect.
Casos: Twitter DM deeplink (`redir-impacto-e-encadeamento` cita a injeção).
Aqui o foco é o **destino**: se o deeplink aceita `url=https://evil.test`, o app
abre o site externo no contexto do app (sem barra de endereço).

## 4. QR code e "abrir link" automático

Leitores de QR que abrem o link **sem confirmação** transformam qualquer QR em
open redirect:

Caso real (Brave #1946534): o scanner abre o site imediatamente, sem mostrar a
URL. Impacto: phishing sem consentimento. Teste o leitor/“abrir em” do cliente,
não só o servidor.

## 5. Browser que "segue" o redirect sozinho

Alguns clientes resolvem o `Location` sem consultar o servidor intermediário
(linkshim, `l.facebook.com/l.php?u=`):

Caso real (Brave #1579374): o Brave pediu direto ao destino, pulando a checagem
do Facebook. Isso amplia o impacto de qualquer open redirect (o filtro do
provedor é ignorado). Registre como bug do **cliente**, se for o escopo.

## 6. `javascript:`/`data:` como "protocolo"

Se o parâmetro aceita `javascript:`, o redirect é na verdade **XSS**:

```
next=javascript:alert(93471)
```

Caso real (MoPub #683298): `next=` aceitava `javascript:` → XSS além do open
redirect. Registre como XSS (skill de XSS), não como open redirect, quando o
efeito é execução.

## Checklist

- [ ] Esquema customizado (`scheme://`) aceito no parâmetro de destino?
- [ ] Token/`access_token` anexado ao redirect (vaza para o protocolo)?
- [ ] `intent://` + `S.URL` → WebView carrega URL arbitrária?
- [ ] Activity exported/browsable que recebe `URL`?
- [ ] Deeplink aceita `url=`/`next=` externo?
- [ ] Leitor de QR/“abrir link” sem confirmação?
- [ ] `javascript:`/`data:` aceito (é XSS)?

## Evidência mínima (`record_finding`)

- `evidence`: a URL deeplink/intent e o comportamento (redirect, abertura de
  WebView, token anexado) — `adb`/curl/screenshot do operador.
- `control_evidence`: deeplink com destino legítimo do app.
- `impact`: token roubado, phishing sem barra de endereço, XSS na WebView.

## Cobertura (`record_coverage`)

- `esquema` — protocolo customizado aceito?
- `token` — token/credencial vai junto?
- `webview` — activity exported carrega URL arbitrária?
- `qr` — cliente abre sem confirmação?

## Falsos positivos e kill signals

- Esquema customizado aceito mas o app **valida** o host do destino → sem
  redirect externo.
- `intent://` só abre telas internas (sem `S.URL`) → sem efeito.
- QR mostra a URL e pede confirmação → impacto baixo/não é achado.
- `javascript:` bloqueado (403) e nenhum destino externo → sem achado.

## Orçamento e parada

- Foque no fluxo que carrega **token** (`identity`, `callback`, `return`): é onde
  o impacto é ATO.
- Um deeplink confirmado (com `adb`/screenshot) basta; não teste todos os
  esquemas.
- Sem app/emulador, registre como hipótese com o código do handler e a
  limitação (agente não executa mobile).
