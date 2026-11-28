---
title: Misconfig — Subdomain takeover (CNAME órfão)
tags: [misconfig, subdomain-takeover, cname, dangling, fastly, unbounce, instapage, heroku, github-pages, vercel]
upstream: hexbrainai.com (HackerOne #159156 hacker.one/instapage, #154425 fastly.sc-cdn.net, #407355 demo.greenhouse.io/unbounce, #2706358 mozilla/fastly, #863551 resources.hackerone.com, #1474784 brand.zen.ly, #2269867/#2545012 mozaws.net, #2899858 firefox.com, #2523654 GitLab pages, #387760 shipt, #428651 Flock)
---

# Misconfig — subdomain takeover (CNAME órfão)

> Takeover acontece quando um subdomínio aponta (CNAME) para um serviço de
> terceiros que **não está mais reivindicado**. Quem reivindicar o recurso no
> provedor passa a **servir conteúdo sob o domínio da vítima**. A prova é servir
> um HTML seu em `subdominio.alvo.com`.

## Quando usar

- Recon lista CNAMEs para serviços gerenciados: `*.unbouncepages.com`,
  `*.fastly.net`, `*.herokudns.com`, `*.github.io`, `*.vercel-dns.com`,
  `*.cloudfront.net`, `*.azurewebsites.net`, `*.readme.io`, `*.instapage.com`.
- O DNS responde mas o host de destino retorna "não encontrado"/"unclaimed".
- Você vê página default do provedor ("There isn't a GitHub Pages site here").

## 1. Encontrar CNAMEs órfãos

```bash
# enumera subdomínios e resolve o CNAME
for h in $(cat subs.txt); do
  echo "$h -> $(dig +short CNAME "$h")"
done

# host aponta para provedor, mas o destino não existe?
dig +short CNAME brand.alvo.com          # ex.: brand.zen.ly -> unclaimed
dig +short brand.alvo.com                # sem A/AAAA válido = sinal
curl -sI https://brand.alvo.com          # "no such app"/"unclaimed"/404 do provedor
```

Sinais de órfão:

- CNAME para o provedor **e** resposta de erro específica do provedor
  (`NoSuchBucket`, `There isn't a GitHub Pages site here`,
  `No such app`, `404 Not Found` do edge).
- NXDOMAIN no host de destino do CNAME.

## 2. Provedores e como reivindicar (para provar)

| Provedor | CNAME típico | Como reivindicar |
|---|---|---|
| GitHub Pages | `*.github.io` | criar repo + `CNAME` com o subdomínio |
| Heroku | `*.herokudns.com` | `heroku domains:add` em app novo |
| Vercel | `*.vercel-dns.com` | adicionar domínio em projeto novo |
| Unbounce | `unbouncepages.com` | criar landing page e associar domínio |
| Fastly | `*.fastly.net` | criar serviço Fastly com o domínio |
| Instapage | `*.instapage.com` | criar página e associar |
| Azure | `*.azurewebsites.net` | criar Web App e verificar domínio |
| Shopify | `shops.myshopify.com` | loja + domínio |

Casos reais: `hacker.one` apontava para Instapage (#159156), `demo.greenhouse.io`
para `unbouncepages.com` (#407355), `fastly.sc-cdn.net` (#154425) e
`addons-preview-cdn.mozilla.net` via Fastly (#2706358).

## 3. Prova mínima (sem pagar plano caro)

Alguns provedores exigem plano pago (Unbounce). Nesses casos a prova aceitável é:

1. mostrar o CNAME órfão (`dig`) **e** a página de erro do provedor;
2. provar que o recurso está **não reivindicado** (ex.: painel do provedor
   mostrando o nome disponível);
3. se possível, hospedar um HTML de canário e acessá-lo pelo subdomínio
   (`misconf-93471` no corpo).

```html
<!-- conteúdo servido no subdomínio tomado -->
<h1>misconf-93471</h1>
```

Acesse `https://subdominio.alvo.com/` e veja o canário = takeover confirmado.

## 4. Impacto (o que eleva a severidade)

- **Cookies** do domínio pai (se o subdomínio herda escopo de cookie) → sessão.
- **OAuth `redirect_uri`** no subdomínio → roubo de código → ATO.
- **Phishing** com o domínio legítimo (login falso).
- **CSP/`script-src`** confiando no subdomínio → XSS/bypass.
- Bypass de allowlist de e-mail/domínio.

Takeover de subdomínio que serve login/OAuth é High/Critical; um subdomínio
estático sem cookies é Low/Medium (ver `misconfig-triagem-e-impacto`).

## 5. Variantes

- **Dangling A/AAAA** para IP de cloud reciclado.
- **Dangling NS/MX** (menos comum, impacto alto em e-mail).
- **CNAME para bucket** (S3/GCS/Azure Blob) removido → serve conteúdo do bucket.
- **Subdomínio de terceiros** (ex.: `*.mozaws.net`) — mesma lógica, dono é o
  provedor.

## Evidência mínima (`record_finding`)

- `subdomain` + o CNAME observado (`dig +short CNAME`).
- `evidence`: a resposta de erro do provedor **ou** o HTML de canário servido no
  subdomínio.
- `control_evidence`: um subdomínio irmão **ativo** apontando para o mesmo
  provedor (mostra que o normal é servir conteúdo legítimo).
- `impact`: cookie/OAuth/phishing alcançável.

## Cobertura (`record_coverage`)

- `cname` — qual provedor e host de destino?
- `orfao` — destino NXDOMAIN/erro de provedor?
- `reivindicado` — você conseguiu servir conteúdo?
- `impacto` — cookies/OAuth/phishing?
- `negativos` — subdomínios com CNAME **ativo** (não tomáveis).

## Falsos positivos e kill signals

- CNAME para serviço **ativo** (recurso existe e serve conteúdo do dono).
- Página de erro genérica do provedor **sem** CNAME órfão (pode ser bloqueio).
- Domínio já reivindicado por terceiro legítimo.
- Wildcard DNS que responde a qualquer nome (não é takeover).
- `dig` mostra CNAME mas o provedor rejeita a reivindicação (proteção de
  domínio).

## Orçamento e parada

- Enumere CNAMEs primeiro; só investigue os que apontam para provedores
  removíveis.
- Prova mínima: CNAME órfão + página de erro do provedor já sustenta o achado;
  servir HTML eleva a confiança.
- Não pague planos caros para "provar"; documente o órfão e o canário quando
  possível.
