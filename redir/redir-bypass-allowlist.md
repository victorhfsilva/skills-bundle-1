---
title: Open Redirect — Bypass de allowlist e parsing de URL
tags: [redir, open-redirect, bypass, allowlist, userinfo, encoding, unicode, rtlo, punycode]
upstream: hexbrainai.com class=REDIR (HackerOne #320376, #3933198, #840736, #291750, #635597, #299403, #103772, #411723, #108113)
---

# Open Redirect — bypass de allowlist e parsing de URL

> O alvo rejeitou `https://evil.test`? Então ele valida algo. A maioria dos
> bypasses explora a diferença entre **como o validador lê a URL** e **como o
> navegador a resolve**. Uma allowlist correta só é segura com parsing real.

## Quando usar

- Existe filtro/allowlist (só `http(s)`, só o próprio domínio, só caminho
  relativo) e você precisa de uma variação que passe.
- O valor é concatenado a uma base (`base + input`) — a classe mais comum.

## 1. Userinfo (`@`) — a validação olha o host, o navegador olha o authority

O clássico: o validador vê o domínio legítimo **antes** do `@`; o navegador vai
para o host **depois** do `@`.

```
https://ALVO@evil.test
https://ALVO:pass@evil.test
```

Caso real (WordPress.org/openverse): a base é `https://openverse.wordpress.net`
(sem barra final) e o path remove o prefixo, então
`/openverse/openverse@evil.example/` vira
`https://openverse.wordpress.net@evil.example/` → authority = `evil.example`.
`parse_url(..., PHP_URL_HOST)` continua retornando `wordpress.org`, então a
allowlist de SSO **aceita** (#3933198). Ver `redir-path-e-normalizacao`.

## 2. Sufixo de hostname (`ALVO.evil.test`)

Validação por `startsWith`/`endsWith`/regex sem âncora:

```
https://ALVO.evil.test          (se valida "começa com ALVO")
https://evil.test.ALVO          (se valida "termina com ALVO")
```

Caso real (Shopify): `checkout_url=.np` concatenado ao shop vira
`sehyoginfoshop.myshopify.com.np` (#103772).

## 3. Path confusion / slash tricks

Quando o filtro espera caminho relativo (`/...`), use formas que o navegador
resolve como scheme-relative:

```
//evil.test
/\evil.test          (barra invertida; Chrome/Firefox tratam \ como /)
/%5Cevil.test        (idem, codificado)
/..//evil.test       (traversal + // → protocol-relative)
////evil.test        (múltiplas barras)
```

Casos: Lovable `/\google.com` (#3581815) e `/..//google.com` (#3599248);
Affirm `///google.com` (#1213580); Omise `////bing.com` (#504751); Semrush
`/\google.com` (#716976). Detalhes de normalização em
`redir-path-e-normalizacao`.

## 4. Codificação e caracteres Unicode

- **Dupla codificação**: `%2f%2f` → `//`, `%252f%252f` quando há dois decodes.
- **Fullwidth dot** `。` (U+3002, `%E3%80%82`) no lugar do `.` — bypassa
  linkfilters que comparam `evil.test` (Steam #291750).
- **Controles** no esquema: `jav&#x09;ascript:` (XSS) ou `Http:` com case
  diferente.
- **`%00`** para truncar antes de `http-equiv` (ver quebra de `<meta>` em
  `redir-impacto-e-encadeamento`).

## 5. Esquema com case/forma alternativa + IP decimal

O filtro procura `http` no começo; mude o case e use um IP em decimal:

```
next=Http:3627732462        (3627732462 = IP decimal de google.com)
```

Caso real (Chaturbate #411723). O parser do navegador normaliza
`Http:` → `http:`; a validação que só olha minúsculas é enganada.

## 6. RTLO / bidi / punycode (spoofing do texto exibido)

Caracteres bidirecionais invertem a ordem visual do domínio:

```
%E2%80%AE   RTLO (right-to-left override)
%E2%80%8E   LRM
%E2%80%91   non-breaking hyphen
%E2%80%A9   paragraph separator
%E2%80%AA   RTL embedding
```

Casos: HackerOne redirect page `google.com@%E2%80%AE@moc.rettiwt` (#299403);
Twitter `unsafe_link_warning?unsafe_link=https://%E2%80%AEmoc.rettiwt` (#635597).
O navegador mostra `twitter.com` mas vai para `xn--...`. É spoofing de domínio,
não redirect clássico — mas é o mesmo sink e o impacto é phishing.

## 7. Non-ASCII que vira `?` **depois** da validação

No Digits, o validador comparava o hostname corretamente, mas `%ff` (não-ASCII)
era convertido em `?` ao montar o header:

```
input:  https://attacker.com%ff@www.periscope.tv   → passa (host = periscope.tv)
output: https://attacker.com?@www.periscope.tv     → host = attacker.com
```

Caso real (#108113): vazamento de credencial OAuth → ATO. Regra: se a validação
e a emissão usam parsers diferentes, teste um caractere que um deles normaliza.

## 8. Case-insensitive scheme (RFC 3986)

`HTTPS://` é URL válida; se a comparação é case-sensitive, ela "não reconhece"
e cai no caminho inseguro:

```
/proxy_image/HTTPS%3A%2F%2Fevil.test%2F
```

Caso real (Basecamp HEY #3972760): `HTTPS://` não é proxyado e o endpoint faz
`302` para a URL crua. Ver `redir-impacto-e-encadeamento` (bypass de allowlist
do app desktop).

## Checklist de bypass

- [ ] `@` (userinfo) — o validador vê o host antes do `@`?
- [ ] sufixo/prefíxo de host (`ALVO.evil.test`).
- [ ] `//`, `/\`, `/%5C`, `/..//`, `////`.
- [ ] dupla codificação (`%252f`).
- [ ] Unicode (fullwidth dot, bidi, `%00`).
- [ ] case do esquema (`Http:`), IP decimal.
- [ ] parser divergente (valida com A, emite com B).

## Evidência mínima (`record_finding`)

- `evidence`: o payload + o `Location` externo **exato** que o alvo emitiu.
- `control_evidence`: `https://evil.test` (rejeitado) vs o bypass (aceito),
  provando que houve bypass de filtro.
- `impact`: declare se exige login/clique e para onde vai o usuário.

## Cobertura (`record_coverage`)

- `allowlist` — o que o filtro parece validar?
- `bypass` — qual família funcionou (`@`, sufixo, slash, encoding, unicode)?
- `parser-divergente` — validação vs emissão divergem?
- `controle` — destino direto foi rejeitado?

## Falsos positivos e kill signals

- Bypass só muda o texto exibido, mas o `Location` final continua same-origin
  → não é redirect externo (no máximo spoofing).
- `//evil.test` refletido mas o app prefixa `https://ALVO/` antes → resolve
  `ALVO//evil.test` (mesma origem).
- Navegador normaliza `\` para `/`, mas o app usa um parser que não — confira o
  `Location` emitido, não só o payload.
- Allowlist com match exato + parsing real (sem concatenação) → sem bypass.

## Orçamento e parada

- Comece pela forma mais provável dado o que você viu: concatenação → `@`/`//`;
  `startsWith` → sufixo; linkfilter → unicode.
- Uma família de bypass confirmada basta; não teste as 8 em todo parâmetro.
- Se allowlist + parsing forem corretos, registre e volte para
  `redir-deteccao-e-contexto`.
