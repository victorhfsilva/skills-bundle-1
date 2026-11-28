---
title: Auth — Credenciais e tokens expostos / hardcoded
tags: [auth, credenciais, token, hardcoded, repo, asar, source-map, env, api-key, s3]
upstream: hexbrainai.com (HackerOne #1087489 Shopify GH token, #716292 Starbucks JumpCloud, #649322 Equifax, #291057 Valve MySQL, #179103 Imgur docker, #638635 Trint secret, #753602 RabbitMQ default)
---

# Auth — credenciais e tokens expostos / hardcoded

> A credencial válida é a conta. Ela vaza em repo público, `.env`, `app.asar`,
> source map, config, Docker registry, ou hardcoded no cliente. A prova é usar o
> token/credencial e ver o acesso concedido.

## Quando usar

- Recon encontra repos, JS bundles, source maps, APKs/asar, `.env`, configs.
- Você vê `GH_TOKEN`, `*_SECRET`, `api_key`, `password`, `AKIA…`, connection
  strings.
- Serviços expostos com default creds (RabbitMQ, Docker registry, Jenkins).

## 1. Token em bundle/app/repo

Shopify #1087489: `GH_TOKEN` num `app.asar` → read/write nos repos privados.
Equifax #649322: credencial no GitHub. Valve #291057: MySQL user/pass em source
disclosure.

```bash
# asar (Electron)
npx asar extract app.asar out/
grep -rE '(GH_TOKEN|AKIA[0-9A-Z]{16}|sk_live_|xox[bp]-|ghp_)' out/
# source map
curl -s https://alvo/static/js/app.js.map | jq -r '.sourcesContent[]' | grep -iE 'secret|token'
```

## 2. Segredo hardcoded no cliente (mint de token)

Trint #638635: `REACT_APP_ZENDESK_SECRET` no bundle → forjar JWT de qualquer
cliente. Sinal: `*_SECRET`/`JWT_SECRET` em JS → ver `auth-token-jwt-e-claims`.

## 3. Credencial de serviço/infra

- Starbucks #716292: API key JumpCloud em repo público → acesso à infra.
- Imgur #179103: Docker registry sem auth.
- Unikrn #753602: RabbitMQ com **credencial default** exposto.

```bash
# RabbitMQ default
curl -s -u guest:guest http://ALVO:15672/api/overview
# Docker registry
curl -s https://ALVO/v2/_catalog
```

## 4. Validar e medir o acesso

Use o token **uma vez** para provar o escopo, sem exfiltrar:

```bash
curl -s -H "Authorization: token $GH_TOKEN" https://api.github.com/user
curl -s -H "Authorization: token $GH_TOKEN" https://api.github.com/orgs/ORG/repos
```

Para AWS: `aws sts get-caller-identity` (se a key estiver exposta). Para DB:
tente 1 query de versão.

## 5. Confirmar

| Credencial | Prova |
|---|---|
| GH/API token | `/user` retorna o dono + escopo |
| JWT secret | token forjado aceito |
| DB/infra | conexão + 1 query/overview |
| default creds | login no painel |

## Evidência mínima (`record_finding`)

- `fonte` (repo/asar/source map/.env) + o arquivo/linha (redija o segredo).
- `evidence`: resposta da API/serviço provando o escopo (identidade, repositório,
  painel).
- `control_evidence`: o mesmo request **sem** o token (401).
- `impact`: o que a credencial alcança (org, infra, dados).

## Cobertura (`record_coverage`)

- `fonte` — onde vazou?
- `tipo` — token/secret/senha/default?
- `escopo` — o que alcança?
- `validado` — usado com sucesso?
- `revogado` — reportado para rotação?

## Falsos positivos e kill signals

- Token **revogado**/expirado (401).
- Segredo é de **sandbox**/placeholder (`xxx`, `changeme`).
- Credencial de baixo impacto sem dados.
- Falso positivo de regex (string que parece token mas não é).
- Token de terceiro público (não da vítima).

## Orçamento e parada

- Valide o token com **1** chamada; não exfiltre dados.
- Redija o segredo na evidência; recomende rotação no report.
- Se o token é de sandbox/baixo escopo, registre e siga.
