---
title: Information Disclosure — Artefatos web, JS e sourcemaps
tags: [info, disclosure, javascript, sourcemap, api-key, hardcoded, frontend, spa]
upstream: hexbrainai.com class=INFO (HackerOne #1065041, #2180521, #2244229, #351555, #3250315, #268382)
---

# Information Disclosure — artefatos web, JS e sourcemaps

> O frontend entrega mais do que a tela: bundles com **chaves de API**,
> **endpoints internos**, **links de Google Docs editáveis**, **sourcemaps** que
> reconstroem o código-fonte e, às vezes, **dados do usuário embutidos em JS
> gerado dinamicamente**.

## Quando usar

- Alvo é SPA/Next/Nuxt/Vue/Angular/React (quase todo app moderno).
- Você encontrou `*.js`, `*.js.map`, `asset-manifest.json`, `_next/`, `_nuxt/`.
- Quer endpoints/segredos antes de atacar a API.

## 1. Coletar os artefatos

```bash
katana -u $TARGET -jc -kf all -d 5 -em js | sort -u > js.txt
# baixe cada .js e guarde
while read u; do curl -s "$u" -o "js/$(echo $u | md5sum | cut -c1-8).js"; done < js.txt
```

Verifique também `asset-manifest.json`, `manifest.json`, `build-manifest.json`,
`/_next/static/`, `/_nuxt/`, `/static/js/`, `/assets/`.

## 2. Sourcemaps (reconstruir o código)

Um `.js` termina com `//# sourceMappingURL=app.js.map` (ou `data:` inline). Baixe
o `.map` e reconstrua:

```bash
# extrai o map de um bundle
tail -c 200 app.js | grep -o 'sourceMappingURL=.*'
curl -s "https://ALVO/static/js/app.js.map" -o app.js.map

# reconstrói a árvore de fontes
npx source-map-explorer app.js.map        # ou
python3 - <<'EOF'
import json,sys,os
m=json.load(open('app.js.map'))
for i,src in enumerate(m.get('sources',[])):
    path=os.path.join('src',src.lstrip('/').replace('..','_'))
    os.makedirs(os.path.dirname(path),exist_ok=True)
    open(path,'w').write((m.get('sourcesContent') or [''])[i] if m.get('sourcesContent') else '')
print("ok",len(m.get('sources',[])))
EOF
```

Grep no fonte reconstruído por: `apiKey`, `secret`, `token`, `password`,
`Authorization`, `Bearer`, `firebase`, `s3`, `http(s)://` (endpoints internos),
`admin`, `internal`.

**Caminhos comuns de map** (fuzzing): `static/js/*.js.map`, `_next/static/chunks/*.js.map`,
`assets/*.js.map`, `dist/*.js.map`, `js/*.map`, `*.css.map` (ver skill de fuzzing).

## 3. Chaves e segredos hardcoded

Casos reais: Google API key (#1065041, #3250315), Cloudinary api secret no APK
(#351555), link de Google Docs editável em JS (#2180521).

```bash
grep -rhoE "(AIza[0-9A-Za-z_-]{35}|AKIA[0-9A-Z]{16}|sk_live_[0-9a-zA-Z]{24}|ghp_[0-9A-Za-z]{36}|xox[baprs]-[0-9A-Za-z-]+)" js/ | sort -u
```

O que **provar** (não basta achar a string):

| Chave | Prova de impacto |
|---|---|
| Google API key | chamar uma API que ela habilita (Maps/Geocode) e mostrar resposta |
| AWS key | `aws sts get-caller-identity` (se permitido) ou listar bucket |
| Cloudinary | `GET api.cloudinary.com/v1_1/<cloud>/usage` com basic auth |
| Firebase | ler/escrever no Realtime DB sem auth |
| GitHub token | `GET api.github.com/user` |

> Chave de **frontend** pública (Maps embed, Stripe publishable) **não é**
> achado — só reporte se houver permissão indevida (ex.: key sem restrição de
> referrer/API) e prove a chamada.

## 4. Links e documentos embutidos

JS/HTML pode conter links para Google Docs/Drive/S3 com permissão de edição ou
leitura pública (#2180521). Extraia e teste:

```bash
grep -rhoE "https://(docs|drive)\.google\.com/[^\"' ]+" js/ html/ | sort -u
grep -rhoE "https://[a-z0-9.-]+\.s3[.-][a-z0-9.-]+\.amazonaws\.com[^\"' ]*" js/
```

Abra o link; se pedir login, **não é** achado. Se abrir o conteúdo → disclosure.

## 5. JS gerado dinamicamente (dados do usuário no bundle)

O Twitter servia `sw.js` com `self.__INITIAL_STATE__ = {"userId":"..."}`
**preenchido pelo cookie do requisitante** (#2244229). Como a SOP não se aplica
a `<script src>`, um site externo importa o JS e lê o `userId`.

Teste: peça um `.js` **com** e **sem** cookie de sessão e faça diff. Se o
conteúdo muda com a identidade, há vazamento cross-origin.

## 6. Endpoints e rotas no bundle

```bash
grep -rhoE "[\"'](/api/[^\"']+|/v[0-9]/[^\"']+|/internal/[^\"']+)[\"']" js/ | sort -u
```

Alimente o fuzzing de parâmetros/rotas (`disclosure-api-e-json-endpoints`) e o
teste de autorização (rotas `admin`/`internal` no bundle costumam não ter guard).

## Evidência mínima (`record_finding`)

- `evidence`: o trecho do bundle/source reconstruído com a chave/endpoint/URL, e
  a **resposta da chamada** que prova o acesso (API respondendo, doc abrindo).
- `control_evidence`: um endpoint/valor sem o segredo (ex.: request sem a chave
  retorna 401), provando que a chave é o que dá acesso.
- `confidence`: `high` com prova de uso; `medium` se só a string foi achada.

## Cobertura (`record_coverage`)

- `bundles` — todos os `.js` coletados?
- `sourcemaps` — `.map` encontrado/reconstruído?
- `secrets` — chaves grepadas e testadas?
- `docs-links` — links de Drive/Docs/S3 extraídos?
- `dynamic-js` — diff com/sem cookie?

## Falsos positivos e kill signals

- Chave pública de frontend (Maps embed, Stripe pk_, reCAPTCHA site key) → não é
  achado por si.
- Sourcemap sem `sourcesContent` e com fontes inacessíveis → pouco valor.
- `.map` que retorna o HTML do SPA (fallback 200) → confirme o `Content-Type`
  (`application/json`).
- Endpoint listado no bundle mas que exige auth e nega corretamente → sem
  achado (vire teste de authz em outra skill).
- Chave expirada/rotacionada → confirme a chamada antes de reportar.

## Orçamento e parada

- Coletar + grep de bundles é barato; faça primeiro.
- Teste **uma** chave promissora de ponta a ponta (prova de uso) em vez de
  listar 10 sem contexto.
- Se não houver `.map` nem chave, registre e vá para a API.
