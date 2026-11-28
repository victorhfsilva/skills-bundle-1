---
title: Information Disclosure — Cache, sessão e memória
tags: [info, disclosure, cache, back-button, logout, memory-leak, librsvg, heartbleed, uninitialized]
upstream: hexbrainai.com class=INFO (HackerOne #2946927, #2107680, #304190, #513236, #315256, #2244229)
---

# Information Disclosure — cache, sessão e memória

> Três famílias que escapam do "HTTP normal": **cache** de página autenticada
> (botão voltar pós-logout), **vazamento de memória** (imagem/SVG/parser) e
> **bibliotecas vulneráveis** (Heartbleed, ImageMagick) que expõem bytes de
> outros usuários.

## Quando usar

- Páginas autenticadas com dados pessoais (perfil, conta, dashboard).
- Upload/processamento de imagem (avatar, preview, PDF) por biblioteca nativa.
- Alvo usa OpenSSL antigo ou conversores de imagem.

## 1. Back button pós-logout (cache)

Caso #2946927: após logout, o botão voltar mostrava nome/e-mail do usuário.

```bash
curl -sI "https://ALVO/account" | grep -iE "cache-control|pragma|expires|set-cookie"
```

Achado se: página autenticada **sem** `Cache-Control: no-store` (e sem
`private`/`no-cache` adequado) e o conteúdo sensível reaparece após logout/back.

Prova (operador, com browser): logar → ver perfil → logout → voltar → dados
visíveis. Sem browser, prove pelos headers ausentes + conteúdo sensível na
resposta autenticada (confiança `medium`).

## 2. Vazamento de memória não inicializada

Caso #2107680: SVG processado por **librsvg antigo** gerava preview com bytes de
memória não inicializada — incluindo **AWS keys** e requests de outros usuários.
Caso #315256: ImageMagick GIF coder → memory disclosure. Caso #513236: memória
do processo em `touch.mail.ru`.

Padrão: uma feature de **processamento de mídia** (avatar, thumbnail, preview,
conversão) roda em biblioteca nativa com CVE de memory disclosure. O atacante
envia um arquivo especialmente construído e extrai o preview/imagem resultante.

Sinais a procurar:

- versões antigas de `librsvg`, `ImageMagick`, `libpng`, `libtiff` (fingerprint
  pelo stack/CVE conhecido);
- conversão server-side de SVG/GIF/PDF para imagem;
- resposta que contém “lixo” visual/bytes não determinísticos.

> É exploração de CVE — registre versão + CVE + PoC; não invente. Prove com um
> artefato gerado e extraia o segredo (redigido).

## 3. Bibliotecas criptográficas (Heartbleed)

Caso #304190: `ubernycmarketplace.com` vulnerável ao Heartbleed.

```bash
# detecção (nmap)
nmap -p 443 --script ssl-heartbleed ALVO
```

Achado se o servidor responde ao heartbeat malformado com memória do processo
(sessões, chaves). Confirme sem exfiltrar dados reais; documente versão do
OpenSSL.

## 4. JS dinâmico com dados do usuário (cache/CDN)

Caso #2244229: `sw.js` com `__INITIAL_STATE__={"userId":...}` preenchido pelo
cookie. Se esse JS é cacheado em CDN sem `Vary: Cookie`, um usuário pode receber
o `userId` de outro. Verifique `Cache-Control`/`Vary` e faça diff com/sem cookie
(ver `disclosure-web-artefatos-e-sourcemaps`).

## 5. Sessão e "estado após sair"

- Conteúdo de programa/report acessível após sair de um programa privado
  (#2278865).
- Export/zip com dados que deveriam sumir após revogar acesso (#182358).

Teste: acessar como A → remover A do recurso → tentar de novo com o token/cache
antigo. Se ainda vê dados → disclosure de estado.

## Fuzzing desta superfície

```bash
# headers de cache em páginas autenticadas
for p in /account /profile /dashboard /settings; do
  echo "== $p"; curl -sI "https://ALVO$p" -b "$COOKIE" | grep -iE "cache-control|pragma|expires"
done
# fingerprint de bibliotecas de imagem
curl -sI "https://ALVO/" | grep -iE "server|x-powered-by"
whatweb $TARGET | grep -iE "imagemagick|librsvg|openssl"
```

Wordlists relevantes: `cache-headers`, `media-paths` (ver skill de fuzzing).

## Evidência mínima (`record_finding`)

- `evidence`: headers da página autenticada (sem `no-store`) **e** o conteúdo
  sensível que reaparece; para memória, o artefato + trecho do segredo (redigido).
- `control_evidence`: a mesma página após logout **com** cache correto (não
  reaparece) ou um usuário sem os dados.
- `confidence`: `high` com reprodução no browser; `medium` só por headers.

## Cobertura (`record_coverage`)

- `cache-headers` — páginas autenticadas sem `no-store`?
- `back-button` — conteúdo reaparece pós-logout?
- `memoria` — biblioteca de mídia vulnerável?
- `heartbleed` — OpenSSL vulnerável?
- `estado-revogado` — acesso persiste após remoção?

## Falsos positivos e kill signals

- `Cache-Control: private, no-store` presente e conteúdo não reaparece → sem
  achado.
- Página pública (sem dado pessoal) cacheada → normal.
- Memory leak "teórico" sem PoC/artefato → não reporte como confirmado.
- Heartbleed patchado (nmap diz não vulnerável) → sem achado.
- Só "versão antiga" sem CVE aplicável e sem PoC → informativo.

## Orçamento e parada

- Headers de cache em 4–5 páginas autenticadas é rápido; faça primeiro.
- Memória/Heartbleed exigem PoC: só reporte com artefato/scan confirmando.
- Sem browser e sem PoC, registre `medium` + limitação; não force severidade.
