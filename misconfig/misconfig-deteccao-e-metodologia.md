---
title: Misconfig — Detecção, mapa de superfície e triagem
tags: [misconfig, conf, deteccao, superficie, baseline, triagem, metodo]
upstream: hexbrainai.com (classe CONF), core-recon-scope-triage.md, core-triage-validation.md
---

# Misconfig — detecção, mapa de superfície e triagem

> Regra de ouro: **misconfiguração só é achado quando você mostra o impacto
> concreto** (dado exposto, ação não autorizada, spoofing entregue, takeover
> servindo conteúdo). "Header ausente" sozinho é ruído; o achado é o que ele
> permite.

## Quando usar

- Primeiro passo de qualquer caçada de misconfig (`--focus misconfig`).
- Recon entregou subdomínios, CDN, endpoints de API, painéis, headers.
- Antes de escolher a técnica: o **ativo** decide a skill
  (`misconfig-subdomain-takeover`, `misconfig-cache-poisoning-e-deception`,
  `misconfig-cors`, `misconfig-actuator-e-debug-endpoints`,
  `misconfig-graphql-e-api-aberta`, `misconfig-clickjacking-e-ui-redressing`,
  `misconfig-postmessage-e-token-leak`, `misconfig-email-e-verificacao`,
  `misconfig-headers-e-transporte`, `misconfig-info-disclosure-e-paineis`,
  `misconfig-cms-e-wordpress`).

## 1. Mapa de superfície (o que mapear antes de testar)

| Ativo | O que coletar |
|---|---|
| DNS | CNAME/A/AAAA, subdomínios, registros órfãos |
| CDN/edge | host do edge, comportamento de cache, `X-Cache`, `Age`, `Via` |
| API | `/graphql`, `/api`, versões, endpoints sem auth |
| Painéis | actuator, debug, pprof, console, admin |
| Headers | CORS, CSP, HSTS, `X-Frame-Options`, `Server` |
| Auth | fluxo de verificação de e-mail, OAuth, postMessage |
| E-mail | SPF, DMARC, DKIM, `helo`, domínios que enviam em nome |
| CMS | WordPress/Joomla/Drupal, `wp-admin`, `setup-config.php` |

## 2. Baseline antes de concluir

Misconfig é **comparativo**: você precisa de um estado "normal" para provar o
desvio.

```bash
# baseline de headers
curl -sI https://ALVO/ | tee baseline_headers.txt
# baseline de CORS (sem Origin)
curl -sI https://ALVO/api/me | grep -i access-control
# baseline de cache
curl -sI https://ALVO/static/app.js | grep -iE 'cache|age|via|x-cache'
```

O achado nasce quando **adicionar** um header/parâmetro/caminho muda o
comportamento de forma insegura.

## 3. Canário de configuração

Assim como em XSS/RCE, use um valor único para atribuir o efeito:

- Origin de teste: `https://canary-misconf-93471.example`
- Host de teste: `canary-93471.example`
- Caminho de cache buster: `?cb=93471`
- Subdomínio de takeover: um HTML com `misconf-93471` no corpo

Se a resposta reflete o canário (ex.: `Access-Control-Allow-Origin:
https://canary-misconf-93471.example`) ou o conteúdo aparece no edge, você
atribuiu o comportamento.

## 4. Classes cobertas pela CONF (mapa rápido)

| Sinal observado | Skill |
|---|---|
| CNAME para serviço removível (unbounce, fastly, heroku, GH pages) | `misconfig-subdomain-takeover` |
| Resposta muda com `X-Forwarded-Host`/backslash/caminho | `misconfig-cache-poisoning-e-deception` |
| `Access-Control-Allow-Origin` reflete Origin | `misconfig-cors` |
| `/actuator/heapdump`, `/debug/pprof`, PhpDebugBar | `misconfig-actuator-e-debug-endpoints` |
| `/graphql` com introspecção / API sem auth | `misconfig-graphql-e-api-aberta` |
| Página sem `frame-ancestors`/`X-Frame-Options` | `misconfig-clickjacking-e-ui-redressing` |
| `postMessage` sem `targetOrigin` / token no Referer | `misconfig-postmessage-e-token-leak` |
| Bypass de verificação de e-mail / SPF ausente | `misconfig-email-e-verificacao` |
| HSTS/TRACE/DMARC/CAA/host validation | `misconfig-headers-e-transporte` |
| Painel/serviço exposto, log ausente | `misconfig-info-disclosure-e-paineis` |
| `wp-admin`, `setup-config.php`, unzip traversal | `misconfig-cms-e-wordpress` |

## 5. Confirmar antes de reportar

Ordem barata → cara:

1. **Exposição passiva**: o dado já está acessível sem explorar nada (painel,
   bucket, API).
2. **Desvio controlado**: você adiciona um header/parâmetro e o comportamento
   muda (CORS, cache, host).
3. **Prova de impacto**: conteúdo do atacante servido (takeover), dado de outro
   usuário (API aberta), e-mail spoofado **entregue**.

Sem (3), registre o primitivo e classifique honestamente (ver
`misconfig-triagem-e-impacto`).

## Evidência mínima (`record_finding`)

- `asset` exato (host, endpoint, header) e o **estado observado**.
- `evidence`: resposta literal com o desvio (header refletido, conteúdo do
  takeover, dado exposto).
- `control_evidence`: a mesma requisição **sem** o gatilho (baseline), mostrando
  que o comportamento só ocorre com ele.
- `impact`: o que a configuração permite (não "poderia").

## Cobertura (`record_coverage`)

- `mapa-superficie` — quantos ativos/classes mapeados?
- `baseline` — estados normais capturados?
- `canario` — valor único atribuído?
- `desvio` — qual configuração mudou o comportamento?
- `negativos` — ativos testados e considerados seguros.

## Falsos positivos e kill signals

- Header ausente (ex.: sem CAA) sem impacto demonstrável → best-practice, não
  achado.
- `Access-Control-Allow-Origin: *` **sem** credentials em conteúdo público →
  não é falha explorável.
- `Server`/versão expostos sem CVE aplicável → informativo.
- `X-Cache: MISS` interpretado como cacheável (não está).
- Subdomínio com CNAME válido para serviço **ativo** → não é takeover.

## Orçamento e parada

- Mapeie ativos e baselines antes de disparar gatilhos; evita "não tem nada".
- 2 ciclos sem desvio → registre negativos e passe ao próximo ativo.
- Nunca conclua severidade sem a prova de impacto; use
  `misconfig-triagem-e-impacto`.
