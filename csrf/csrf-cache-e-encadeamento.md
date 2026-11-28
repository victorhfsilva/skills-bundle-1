---
title: CSRF — Cache, vazamento de token e encadeamento de impacto
tags: [csrf, web-cache-deception, token-leak, ato, chain, xss, idor, multistage, impact]
upstream: hexbrainai.com class=CSRF (HackerOne #260697, #152013, #2736979, #398316, #1208453, #2699029, #127703, #235642)
---

# CSRF — cache, vazamento de token e encadeamento de impacto

> CSRF raramente é aceito como "mudar um campo". O valor está em **encadear**:
> obter o token (cache/Referer), converter em **ATO**, combinar com XSS/IDOR, ou
> executar **multistage** (mudar e-mail → reset → takeover). Esta skill cobre o
> vazamento e o encadeamento.

## Quando usar

- Você tem um CSRF de baixo impacto e precisa elevar.
- Há CDN/cache na frente (Cloudflare/Fastly/Akamai).
- A aplicação tem fluxo multi-etapas (verificação de e-mail, 2FA, recuperação).

## 1. Web Cache Deception para vazar o token

Caso #260697 (Discourse + Cloudflare): páginas autenticadas **sem `no-cache`**
expõem o `<meta name="csrf-token">` e username; adicionar uma extensão "cacheável" faz o CDN
cachear a resposta da vítima.

```
/u/my/preferences.css        → 200 + <meta name="csrf-token" ...>
/u/x.css                     → 404 mas ainda com o csrf-token da vítima
```

Fluxo: vítima visita a URL com `.css` → CDN cacheia → atacante busca a mesma URL
de outra sessão (`CF-Cache-Status: HIT`) e lê o token.

```bash
curl -s "https://ALVO/u/x.css" -b "$COOKIE" | grep -o 'csrf-token[^>]*'
curl -s "https://ALVO/u/x.css" | grep -o 'csrf-token[^>]*'   # outra sessão, cache hit
```

Verifique `Cache-Control`, `Vary`, `CF-Cache-Status`/`X-Cache`/`Age`. **Só é
achado se a resposta da vítima for servida a outro.**

## 2. Token em URL → Referer leak

Se o token está na URL (reset, convite) e a página carrega recursos de terceiros
(analytics, imagens), o `Referer` entrega o token. Caso #787160/#482743
(Rockstar/Facebook OAuth code via referer).

```bash
# página com token na URL; observe requests externos
# ausência de Referrer-Policy: no-referrer aumenta o risco
curl -sI "https://ALVO/reset?token=SECRET" | grep -i referrer-policy
```

## 3. CSRF → XSS

Caso #152013 (Rockstar): CSRF em `set.php` (`age=PAYLOAD`) grava o payload que
dispara stored XSS em `get.php`. Caso #2736979 (DoD): "CSRF to XSS". Sempre que
um CSRF grava um campo renderizado em HTML, teste se o campo vira XSS.

## 4. CSRF + IDOR / multistage → ATO

Caso #398316 (Open-Xchange): CSRF + IDOR no Document Converter expõe arquivos.
Caso #1208453 (GSA): CSRF **multistage** (`changeQAOktaAnswer` →
`changePwOktaAnswer`) → ATO. Caso #2699029/#2712857 (DoD): CSRF → ATO.

Cadeias típicas:

1. CSRF muda **e-mail** para o do atacante → reset de senha → ATO.
2. CSRF desativa **2FA** → login com senha vazada.
3. CSRF troca **perguntas de segurança** → recuperação → ATO.
4. CSRF cria **API token/app** → acesso persistente.

Prove a cadeia inteira na conta de teste; cada elo é uma request.

## 5. CSRF + subdomain takeover / XSS de subdomínio

Caso #172137 (Ubiquiti): bypass de autenticação em `sso.ubnt.com` via **subdomain
takeover** de `ping.ubnt.com` — o domínio "confiável" é controlado pelo atacante,
que forja o fluxo. Combine com a skill de takeover do pacote de recon.

## 6. CSRF como parte de exploit de CVE

Caso #2326194 (Argo CD): CSRF na API → criar Application → pod com privilégio
admin no cluster (compromisso de Kubernetes). Caso #1466765 (Grafana CVE-2022-
21703): CSRF em Grafana. Quando o alvo roda software conhecido, verifique a CVE
de CSRF e o PoC oficial.

## 7. Impacto: como escrever para não ser "baixo"

1. Nomeie a ação e o **estado alterado** (e-mail, senha, 2FA, token, pagamento).
2. Mostre a **cadeia** até o efeito final (ATO/fraude/compromisso).
3. Prove com **duas** contas (vítima de teste + atacante) e navegador.
4. Se for só "mudar um campo" sem consequência, seja honesto: severidade baixa.

## Evidência mínima (`record_finding`)

- `evidence`: o PoC cross-site + o **estado final** na conta de teste (e-mail
  alterado, 2FA off, token criado) e, se for cadeia, cada request.
- `control_evidence`: a mesma ação sem cookie (falha) ou com token válido
  (aceita), provando a falha de proteção.
- `confidence`: `high` com a cadeia reproduzida; `medium` se só um elo.

## Cobertura (`record_coverage`)

- `cache-token` — token cacheado/servido a outro?
- `referer` — token na URL vaza?
- `encadeia-xss` — campo gravado vira XSS?
- `multistage` — cadeia até ATO?
- `impacto` — efeito final demonstrado?

## Falsos positivos e kill signals

- Cache com `Vary: Cookie`/`no-store` e token não servido a outro → sem leak.
- Token na URL mas página tem `Referrer-Policy: no-referrer` e nenhum request
  externo → sem leak.
- Cadeia que exige que a vítima **clique** em cada elo e o token de uso único
  quebra o fluxo → impacto parcial.
- CSRF de ação sem consequência (ex.: mudar preferência cosmética) → baixo.
- Subdomínio na allowlist **não** tomável → sem bypass.

## Orçamento e parada

- Priorize a cadeia de maior impacto (e-mail/2FA/token) e prove de ponta a ponta.
- Não exfiltre dados além do mínimo; use contas de teste.
- Se o programa exclui CSRF de baixo impacto e você não achou cadeia, registre a
  limitação em vez de forçar severidade.
