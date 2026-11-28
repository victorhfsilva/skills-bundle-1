---
title: CSRF — Origin, Referer e validação de origem
tags: [csrf, origin, referer, regex-bypass, null-origin, safari, referer-leak, subdomain]
upstream: hexbrainai.com class=CSRF (HackerOne #975983, #790061, #201326, #787160, #482743, #2513333)
---

# CSRF — Origin, Referer e validação de origem

> Quando não há token, a defesa costuma ser checar `Origin`/`Referer`. Quase
> sempre a checagem é **frouxa**: substring, regex sem âncora, `null` aceito, ou
> o header pode ser omitido. E às vezes o `Referer` **vaza** o token.

## Quando usar

- O app rejeita request cross-site "por origem" (403 com mensagem de Origin).
- Você suspeita de validação por `Referer`/`Origin`.
- Existe fluxo OAuth/SSO que depende de `Referer` (ver `csrf-oauth-e-sso`).

## 1. Testar a ausência dos headers

Muitas checagens só rodam **se** o header existe. Requisições de formulário/`img`
podem não enviar `Origin`; e você pode removê-lo com proxy:

```bash
# sem Origin e sem Referer
curl -s -o /dev/null -w '%{http_code}\n' -b "$COOKIE" -X POST \
  -H 'Origin:' -H 'Referer:' -d 'email=a@evil.test' https://ALVO/account/email
# Origin: null
curl -s -o /dev/null -w '%{http_code}\n' -b "$COOKIE" -X POST \
  -H 'Origin: null' -d 'email=a@evil.test' https://ALVO/account/email
```

Se aceita `null` ou ausência → CSRF (iframes sandbox/`data:` produzem `null`).

## 2. Bypass de regex/allowlist de origem

| Padrão frouxo | Bypass |
|---|---|
| `origin.includes("alvo.com")` | `https://alvo.com.evil.test` |
| `startsWith("https://alvo.com")` | `https://alvo.com.evil.test` |
| `endsWith(".alvo.com")` | `https://evil.alvo.com` (se você controla) |
| sem âncora | `https://evil.test/?alvo.com` |
| compara só hostname | userinfo `https://alvo.com@evil.test` |

Caso CS Money (#975983): Referer validado por regex; adicionar `{`/`}` ao domínio
(`new.cs.money{.attacker.com`) passava **no Safari**, que carrega domínios com
esses caracteres. Teste também `%`, `%00`, `\`, case.

```
Referer: https://new.cs.money{.attacker.com/exploit
```

## 3. Origin do próprio site via subdomínio

Se a validação aceita **qualquer** `*.alvo.com`, um subdomínio com XSS/takeover
fornece a origem "válida" (mesma ideia do SameSite sibling). Combine com
`csrf-samesite-e-cookies`.

## 4. `Referer` vazando token

Caso #787160/#482743 (Rockstar): o `Referer` (ou uma URL intermediária) carrega
o token/código OAuth para um domínio externo. Se o token está na URL e a página
faz request para terceiros (analytics, imagem), o `Referer` o entrega.

Teste: coloque o token na URL e observe requests de terceiros (analytics,
`img`, `script`). `Referrer-Policy: no-referrer` ausente = risco.

## 5. Métodos que não enviam Origin

- `<img>`, `<script>`, `<link>`, formulário GET: podem ir sem `Origin`.
- `fetch`/XHR cross-origin: enviam `Origin` (não dá para forjar, mas `null` é
  possível via sandbox).
- Navegação top-level GET: `Referer` pode vir truncado/omitido por política.

## 6. Content-Type como "defesa" de origem

Apps exigem `application/json` e assumem que só same-origin envia JSON — falso:
`text/plain` é "simple request" e não dispara preflight. Ver `csrf-json-e-api`.

## Evidência mínima (`record_finding`)

- `evidence`: request cross-origin (ou com `Origin` frouxo/`null`) que produziu
  efeito, com o header usado e a resposta.
- `control_evidence`: request com `Origin` de **outra** origem rejeitada, e a
  com origem legítima aceita — provando que o bypass fura a checagem.
- `confidence`: `high` com efeito; `medium` se só a resposta sem confirmar estado.

## Cobertura (`record_coverage`)

- `headers-ausentes` — sem Origin/Referer aceita?
- `null-origin` — `Origin: null` aceita?
- `regex` — bypass de substring/âncora?
- `safari` — caracteres `{`/`}`/`%` no host?
- `referer-leak` — token na URL vaza?

## Falsos positivos e kill signals

- `Origin` ausente **e** token obrigatório → sem bypass (token é a defesa real).
- Validação com comparação **exata** de origem e `null` rejeitado → sem CSRF.
- Regex que rejeita sufixo/userinfo corretamente → sem bypass.
- `Referer` truncado mas o token não está na URL → sem leak.
- Bypass só funciona num navegador antigo e sem impacto moderno → declare a
  limitação de versão.

## Orçamento e parada

- Teste ausência e `null` primeiro (2 requests).
- Depois a família de regex mais provável dado o comportamento observado.
- Se a validação é exata e `null` é rejeitado, registre e vá para token.
