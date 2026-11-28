---
title: Misconfig — Cache poisoning e cache deception
tags: [misconfig, cache, poisoning, deception, cdn, backslash, unkeyed, dos, host-header]
upstream: hexbrainai.com (HackerOne #1695604 Shopify backslash DoS, #1848940 Shopify Linkpop path, #1219038 Rockstar DoS, #492841 Postmates, #960618 InnoGames, #1976449 Mozilla MDN, #537564 tradus.com)
---

# Misconfig — cache poisoning e cache deception

> Cache poisoning explora a **divergência** entre o que o edge usa como chave de
> cache e o que o origin interpreta. Você "envenena" uma entrada e o edge serve
> seu conteúdo a outros usuários. Cache deception faz o edge cachear uma página
> **autenticada** e servi-la a quem não deveria.

## Quando usar

- O alvo está atrás de CDN (Cloudflare, Fastly, Akamai, Shopify CDN, CloudFront).
- Headers `X-Cache`, `Age`, `Via`, `CF-Cache-Status` presentes.
- Você vê normalização inconsistente de caminho/host/header entre edge e origin.

## 1. Achar a divergência (o núcleo)

Cache poisoning exige que **o edge cacheie** algo que o origin gerou a partir de
input **não chaveado** (header/param/caminho).

Casos reais:

- **Backslash vs. slash** (Shopify #1695604): edge tratava `\` e `/` como
  iguais; origin dava 404 para `\`. Requisições com `\` cacheavam um **404** para
  o caminho legítimo → DoS em JS de várias lojas.
  ```http
  GET /static/javascripts/vendor/bugsnag.v7.4.0.min.js HTTP/1.1
  Host: cdn.shopify.com\static\javascripts\vendor\bugsnag.v7.4.0.min.js
  ```
- **Path regex** (Shopify Linkpop #1848940): `https://amazon.ca/dp/[VICTIM]/../[ATTACKER]`
  era cacheado e servia o produto do atacante para quem adicionasse o link.
- **Uppercase em caminho inválido** (InnoGames #960618) e **header que gera 400
  cacheado** (Rockstar #1219038) → DoS: o edge guarda a resposta de erro.
- **Unkeyed header** (`X-Forwarded-Host`, `X-Forwarded-Scheme`) refletido em
  redirect/HTML cacheado.

## 2. Teste controlado (sempre com cache buster)

**Nunca** envenene a URL de produção sem um buster — você causa DoS real.

```bash
# buster único por teste
curl -s "https://ALVO/static/app.js?cb=93471" -H "X-Forwarded-Host: canary-93471.example" -D -
# observe X-Cache/Age: MISS -> HIT na segunda requisição
curl -s "https://ALVO/static/app.js?cb=93471" -D - | grep -iE 'x-cache|age|cf-cache'
```

Se o segundo request retorna seu conteúdo/redirect **sem** o header, o edge
cacheou a versão envenenada.

## 3. Cache deception

Faça o edge cachear uma página **autenticada** adicionando extensão estática:

```http
GET /account/settings.css HTTP/1.1
Cookie: session=DA_VITIMA
```

Se `/account/settings` (autenticado) é cacheado sob `/account/settings.css`
(estático), um atacante sem sessão lê os dados da vítima. Caso tradus.com
(#537564): web cache deception levou a enumeração de nome/user_id.

Regras: precisa de vítima autenticada acessando a URL "estática"; a extensão
(`.css`, `.js`, `.png`, `;.css`, `%2e`) confunde o cache.

## 4. Impacto

| Efeito | Severidade |
|---|---|
| DoS (404/erro cacheado) | Medium (podendo ser High em massa) |
| Conteúdo do atacante servido (XSS/redirect) | High |
| Dado autenticado de vítima (deception) | High/Critical |
| Poisoning de JSON/API | High |

## Evidência mínima (`record_finding`)

- `url` + header/caminho divergente + o **cache buster** usado.
- `evidence`: sequência MISS→HIT mostrando o conteúdo envenenado servido a uma
  requisição **limpa** (sem o header).
- `control_evidence`: a mesma URL com buster **diferente** (não envenenada),
  retornando o conteúdo legítimo.
- `impact`: quem consome a URL (usuários, outras lojas, API).

## Cobertura (`record_coverage`)

- `edge` — qual CDN e headers de cache?
- `divergencia` — backslash/caminho/header/uppercase?
- `keyed` — o input entra na chave de cache?
- `deception` — página autenticada cacheada?
- `impacto` — DoS / conteúdo / dado.

## Falsos positivos e kill signals

- `X-Cache: MISS` sempre (não cacheia) → sem poisoning.
- `Vary: *` ou cache por cookie/authorization → não cacheia por URL.
- Conteúdo envenenado **não** é servido a requisição limpa (não persistiu).
- `Cache-Control: private/no-store` no origin.
- Diferença causada por A/B test, não por cache.

## Orçamento e parada

- **Sempre** cache buster; sem ele você é um ataque DoS real.
- Prove MISS→HIT e a entrega a uma requisição limpa; sem isso, não é poisoning.
- Não amplie o envenenamento (não remova o buster para "testar em massa").
