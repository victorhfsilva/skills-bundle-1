---
title: Access Control — Mobile, componentes exportados e deep links
tags: [access, mobile, android, componentes-exportados, deep-link, intent, webview, deeplink-ato, ios]
upstream: hexbrainai.com (HackerOne #1065500 TikTok Android, #1667998 KAYAK deeplink, #3475626 LinkedIn WebViewer, #431002 Android host validation, #3104356 PlayStation Blu-ray sandbox)
---

# Access Control — mobile, componentes exportados e deep links

> No mobile a "fronteira" é o **componente exportado** e o **deep link**. Um
> `Activity`/`Service` exportado sem permissão, ou um deep link que abre uma WebView
> autenticada, entrega ações privilegiadas a qualquer app/página do atacante.

## Quando usar

- Você tem o APK/IPA (ver `apk-redteam-pipeline`/`ios-redteam-pipeline`).
- `AndroidManifest.xml` com `android:exported="true"` em componentes sensíveis.
- Deep links (`scheme://host/path`), App Links, `intent-filter`.
- WebView com `addJavascriptInterface`, `loadUrl` de URL controlável.

## 1. Componentes exportados

TikTok #1065500: "Improper Export of Android Application Components" → cadeia de
bugs levou a RCE no app. Regra: componente `exported` que executa ação sensível
sem checar permissão/chamador é falha.

```bash
# enumera componentes exportados no APK
aapt dump xmltree app.apk AndroidManifest.xml | grep -B2 -A6 'exported'
```

Teste disparar cada componente exportado (`adb shell am start -n pkg/.Activity`)
e ver se executa ação (login, upload, leitura) sem autenticação.

## 2. Deep link → ação autenticada

KAYAK #1667998: deep link (`com.kayak.android`) → **1-click ATO**. O link abria
um fluxo que executava ação na conta (reset/link) com a sessão da vítima.

Teste: `adb shell am start -a android.intent.action.VIEW -d "scheme://host/path?..."`.
Procure deep links que:
- abrem WebView autenticada com URL do atacante;
- disparam "verify email"/"reset"/"link account" com parâmetro controlável;
- carregam token/sessão de parâmetro.

## 3. WebView: URL controlável + JavaScript interface

LinkedIn #3475626: cadeia WebView (`VerificationWebView` → `WebViewerFragment`) com
header estático `CUSTOM_HEADERS` vazava cookies de sessão. Padrão: `loadUrl` com
URL do atacante + `addJavascriptInterface`/headers com credenciais.

Procure: `loadUrl(getIntent().getData())`, `setJavaScriptEnabled(true)`,
`addJavascriptInterface`, headers/cookies estáticos.

## 4. Validação de host em WebView

#431002: "Golden techniques to bypass host validations in Android apps" —
validação de host quebrada (`endsWith`, regex sem âncora, `javascript:`,
`intent://`) permite carregar/executar em contexto confiável.

Teste: `https://alvo.com.atacante.com`, `javascript://alvo.com/%0a...`,
`intent://...`, `file://`, `content://`.

## 5. Sandbox / privilégio desnecessário

PlayStation #3104356: escape do sandbox Blu-ray (BD-J) via duas falhas —
"Execution with Unnecessary Privileges". Teste superfície de mídia/app com
privilégio além do necessário.

## 6. Confirmar

| Prova | Como |
|---|---|
| componente exportado | ação executada via `adb am start` |
| deep link | ação na conta (B) via link |
| WebView | cookie/token de B chega ao seu host |
| host bypass | URL carregada em contexto confiável |

## Evidência mínima (`record_finding`)

- `componente`/`deep link` + o `adb`/intent usado.
- `evidence`: log do dispositivo + efeito (ação executada, cookie no seu servidor)
  e captura da manifest/trecho de código.
- `control_evidence`: o componente **não** exportado (`exported=false`) ou a
  validação de host funcionando com o domínio do atacante rejeitado.
- `impact`: ação/conta alcançada.

## Cobertura (`record_coverage`)

- `exported` — componentes sensíveis exportados?
- `deeplink` — ação autenticada via link?
- `webview` — URL controlável + interface/headers?
- `host-validation` — bypass de host?
- `impacto` — ação/conta.

## Falsos positivos e kill signals

- Componente exportado mas exige `permission`/assinatura do chamador.
- Deep link abre tela **não autenticada** ou exige login.
- WebView com allowlist de host correta (`equals`, não `endsWith`).
- `setJavaScriptEnabled(false)` e sem interface.
- Componente exportado que só exibe tela informativa.

## Orçamento e parada

- Enumere componentes exportados e deep links antes de testar WebView.
- A prova é a ação executada no dispositivo (log/screenshot) + efeito na conta.
- Use conta controlada B; não dispare ATO em conta real.
