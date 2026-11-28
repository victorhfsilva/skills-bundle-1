---
title: Open Redirect — Host header e X-Forwarded-Host
tags: [redir, open-redirect, host-header, x-forwarded-host, content-spoofing, cache, vhost]
upstream: hexbrainai.com class=REDIR (HackerOne #2828499, #1479889, #1444675, #698416, #299835, #1066410)
---

# Open Redirect — Host header e `X-Forwarded-Host`

> Quando o app monta URLs absolutas (links, `Location`, redirecionamentos de
> e-mail, assets) a partir do **host da requisição**, um header controlado
> redireciona a vítima. É a mesma família de "Host header injection", mas o
> efeito prático é open redirect e **content spoofing**.

## Quando usar

- A app gera links absolutos/`Location` usando `Host`/`X-Forwarded-Host`.
- Há fluxos de login, confirmação de e-mail, recuperação de senha, logout.
- Existe proxy/CDN (o `X-Forwarded-Host` costuma ser confiado).

## 1. `Host` header direto

```http
GET / HTTP/1.1
Host: evil.test
```

Se a resposta redireciona para `https://evil.test/...` ou monta links com esse
host, é open redirect por Host header. Caso real (Localize #2828499): trocar o
`Host` faz o site redirecionar para o host injetado.

## 2. `X-Forwarded-Host` (proxy confia)

```http
GET /signin HTTP/1.1
Host: dashboard.alvo.com
X-Forwarded-Host: evil.test
```

Caso real (Omise #1479889 e #1444675): `X-Forwarded-Host: evil.test` no
dashboard faz o "clique aqui para confirmar e-mail" redirecionar para o host
malicioso. Também gera **content spoofing** (texto/URL do host refletido).

Variantes a testar (uma por vez, com controle):

```
X-Forwarded-Host: evil.test
X-Forwarded-Host: evil.test:443
X-Forwarded-Host: alvo.com, evil.test
X-Host: evil.test
X-Forwarded-Server: evil.test
Forwarded: host=evil.test
```

## 3. Onde o host vira destino

- `Location` de `30x` (login/logout/redirect genérico).
- Links absolutos em e-mail (confirmação, reset, convite).
- `<base href>` / canonical / `og:url` (impacto em XSS/base, ver skill de XSS).
- URLs de callback em OAuth/SSO (ver `redir-oauth-e-sso`).

## 4. Content spoofing como impacto adjacente

Se o host é refletido em **texto** da página (não só em link), a vítima vê
conteúdo/URL "do alvo" apontando para o atacante:

```http
X-Forwarded-Host: evil.test
```

Caso real (Omise #1444675): além do redirect, o host aparece em instruções na
página → phishing mais convincente. Registre como impacto adicional, não como
bug separado, quando for o mesmo header.

## 5. Cache poisoning (quando há CDN)

Se a resposta com `X-Forwarded-Host` malicioso é **cacheada**, todos os usuários
recebem o link envenenado. Verifique `Cache-Control`, `Age`, `X-Cache` e repita
a requisição de outro IP para confirmar. Só reporte cache se a resposta
envenenada for **servida a outros** (ver skill de cache poisoning do pacote
`hunt-*`, se disponível).

## 6. Validação que parece correta

- O app pode aceitar `Host` arbitrário mas **não** usá-lo no `Location` → sem
  achado.
- Allowlist de host no `Location` → tente `X-Forwarded-Host` (pode não ser
  validado) e host com userinfo/sufixo (`redir-bypass-allowlist`).
- `Host: alvo.com@evil.test` ou `Host: evil.test#alvo.com` para enganar
  validações frouxas.

## Evidência mínima (`record_finding`)

- `evidence`: requisição com o header e a resposta com `Location`/link para o
  host injetado (literal).
- `control_evidence`: mesma requisição **sem** o header (ou com host correto),
  mostrando `Location`/link normais.
- `impact`: redirect/phishing; se houver cache, prove que outra sessão recebe a
  versão envenenada.

## Cobertura (`record_coverage`)

- `host-header` — `Host` reflete no `Location`/link?
- `xfh` — `X-Forwarded-Host` (e variantes) confiado?
- `sink` — Location / e-mail / base / canonical?
- `cache` — resposta envenenada é cacheada?

## Falsos positivos e kill signals

- Header aceito mas **ignorado** na montagem da URL → sem achado.
- `Location` para host injetado **só** quando a vítima já está no fluxo e não há
  link entregue a outro usuário → impacto baixo; declare.
- Cache com `Vary: Host`/chave que separa por host → sem cache poisoning.
- Reverse proxy sobrescreve `X-Forwarded-Host` com valor confiável → sem efeito.

## Orçamento e parada

- Teste `Host` e `X-Forwarded-Host` em **um** fluxo (login ou reset); se o app
  valida o host no `Location`, não repita em todo endpoint.
- Se houver CDN, faça **uma** tentativa de cache e confirme com outra sessão.
- Sem reflexão no destino, registre e volte para parâmetros (`redir-deteccao-e-contexto`).
