---
title: CSRF — SameSite, cookies e smuggling de cookie
tags: [csrf, samesite, lax, none, strict, cookie-injection, cookie-smuggling, analytics, sibling-subdomain]
upstream: hexbrainai.com class=CSRF (HackerOne #26647, #975983, #260697, #2041007, #2326194, #127703)
---

# CSRF — SameSite, cookies e smuggling de cookie

> `SameSite` é a defesa moderna. Ela falha de três jeitos: cookie **sem** o
> atributo (Lax por padrão em Chrome, mas não em todos), cookie **`None`** (sem
> barreira), e **forja/contaminação de cookie** para driblar validação baseada
> em cookie (double-submit, `csrftoken`).

## Quando usar

- O app não tem token/Origin mas "parece" protegido por cookie.
- Você vê `Set-Cookie` sem `SameSite` ou com `SameSite=None`.
- A defesa é **double-submit** (token no cookie == token no param/header).
- Há endpoint que grava cookies (`?canary=`, `/cookies`) ou analytics.

## 1. Ler a política de cookie

```bash
curl -sI "https://ALVO/login" | grep -i '^set-cookie'
```

| Atributo | Consequência para CSRF |
|---|---|
| ausente | Chrome trata como `Lax`; outros navegadores podem enviar cross-site |
| `SameSite=Lax` | bloqueia POST cross-site; **GET top-level passa** |
| `SameSite=Strict` | bloqueia GET e POST cross-site (forte) |
| `SameSite=None` | enviado sempre → **sem barreira CSRF** |

> `Lax` não é suficiente: um **GET que muda estado** (link/imagem/top-level
> navigation) passa. E o "Lax+POST 2 minutos" do Chrome libera POST em cookies
> recém-criados.

## 2. Sibling subdomain enfraquece SameSite

Caso Argo CD (#2326194): `SameSite=Lax` é inútil se o atacante controla
**outro subdomínio do mesmo site** (`marketing.victim.com` → `argocd.internal.victim.com`),
porque são "same-site". Ataque: XSS em `marketing.*` → `fetch`/`XHR` com
`withCredentials` para o alvo.

```
site = registrable domain (victim.com), não origem
→ subdomínio comprometido = same-site = cookie Lax enviado
```

Teste: encontre qualquer subdomínio com XSS/takeover do mesmo domínio
registrável e use-o como origem do PoC.

## 3. Double-submit cookie: quando o cookie é forjável

Se a defesa é "cookie `csrftoken` == param `csrfmiddlewaretoken`", forjar o
cookie resolve. Formas de forjar:

- **Cookie injection via analytics** (#26647, Django + Google Analytics): o
  cookie `__utmz` inclui o **path do Referer** sem filtro; parsers de cookie
  (Python `http.cookies`) aceitam `]`, `,`, espaço como delimitador → injeta
  `csrftoken=x`:

```
Cookie: __utmz=...utmcct=/r/,]csrftoken=x,
→ parser lê csrftoken=x
```

- **Endpoint que grava cookie** (`?canary=`, `/cookies?name=&value=`) — ver
  skill de XSS de cookies; o mesmo primitivo forja o `csrftoken`.
- **Cookie tossing** de subdomínio: `Domain=.alvo.com` permite que qualquer
  subdomínio escreva o cookie.

## 4. Cookie smuggling (parser quebrado)

Backends que separam cookies por **espaço** (em vez de `;`) permitem esconder um
cookie dentro de outro:

```
Cookie: a=1 csrftoken=x;
→ backend lê dois cookies: a=1 e csrftoken=x
```

Combine com um endpoint que define o cookie externo (ex.: `?canary=`) para
plantar `csrftoken` na vítima (ver `csrf-cache-e-encadeamento`).

## 5. `__Host-` / `__Secure-` e Path

- `__Host-csrf` exige `Secure`, `Path=/`, sem `Domain` — não pode ser
  sobrescrito por subdomínio.
- Cookie com `Domain=.alvo.com` é sobrescrevível por qualquer subdomínio
  (cookie tossing) → CSRF bypass se a validação usa esse cookie.

## 6. Sem `SameSite` + CORS aberto

Se `Access-Control-Allow-Origin` reflete origem **com** credenciais, um `fetch`
cross-origin lê/responde e executa a ação (na prática, CSRF "com resposta").
Caso CS Money/Safari (#975983): Referer com `{`/`}` passava no regex e o Safari
carregava o domínio — ver `csrf-origin-e-referer`.

## Evidência mínima (`record_finding`)

- `evidence`: `Set-Cookie` literal (atributos) + PoC cross-site que executa a
  ação com o cookie.
- `control_evidence`: mesma ação com `SameSite=Strict` (ou sem cookie) que falha.
- `confidence`: `high` com execução no navegador alvo; `medium` se só pelos
  headers (sem browser, declare a limitação).

## Cobertura (`record_coverage`)

- `samesite` — atributo do cookie de sessão?
- `sibling` — subdomínio same-site controlável?
- `double-submit` — cookie forjável?
- `smuggling` — parser separa por espaço?
- `tossing` — cookie com `Domain=.alvo.com`?

## Falsos positivos e kill signals

- `SameSite=Strict` no cookie de sessão e nenhum subdomínio controlável → sem
  CSRF prático.
- `__Host-` + `Strict` + token validado → sem bypass.
- Double-submit com cookie `HttpOnly` e `__Host-` (não forjável) → sem bypass.
- Cookie forjado mas o servidor compara com valor de sessão (não do cookie) →
  validação correta.
- Endpoint de cookie que só grava cookies de analytics (não o de CSRF).

## Orçamento e parada

- Ler `Set-Cookie` é 1 request; classifique antes de tentar PoC.
- Se `Strict` + sem sibling + token session-bound, pare e registre.
- Um primitivo de forja de cookie confirmado basta; encadeie com a ação de
  estado (`csrf-metodologia-e-deteccao`).
