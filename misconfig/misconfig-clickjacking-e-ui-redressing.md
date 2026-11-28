---
title: Misconfig — Clickjacking e UI redressing
tags: [misconfig, clickjacking, ui-redressing, frame-ancestors, x-frame-options, double-clickjacking, iframe]
upstream: hexbrainai.com (HackerOne #591432 Periscope, #921709 WordPress donation, #2119892 pixiv ATO, #2964441 Top Echelon, #3287060 WakaTime double clickjacking, #389145 Shipt admin, #85624 player card, #662287 GitLab RDoc UI redressing)
---

# Misconfig — clickjacking e UI redressing

> Clickjacking engana a vítima a clicar em algo invisível dentro de um iframe do
> alvo. **Header ausente sozinho não é achado**: é preciso uma ação sensível que
> sobreviva ao contexto cross-site (cookies/SameSite) e que o clique realize.

## Quando usar

- Páginas sem `X-Frame-Options`/`Content-Security-Policy: frame-ancestors`.
- Ações sensíveis: login, mudar e-mail/senha, autorizar OAuth, doar, deletar,
  desativar 2FA, admin.

## 1. Verificar frameabilidade (baseline)

```bash
curl -sI https://ALVO/conta/email | grep -iE 'x-frame-options|content-security-policy'
```

| Resultado | Conclusão |
|---|---|
| `X-Frame-Options: DENY/SAMEORIGIN` | não frameável |
| `frame-ancestors 'self'/'none'` | não frameável |
| ausência de ambos | potencialmente frameável → teste |

## 2. Provar que enquadra (browser)

```html
<iframe src="https://ALVO/conta/email" width="1000" height="800"></iframe>
```

Se a página renderiza no iframe, é frameável. Caso pixiv #2119892 ("clickjacking
can lead to account takeover"), a ação em iframe levava a ATO.

> Limite do agente: sem navegador, você prova a **ausência de header** e a
> existência da ação; a sobreposição/clique efetivo é verificação do operador.

## 3. Provar que a ação sobrevive (o que separa achado de ruído)

- A ação muda estado com **um clique** (POST de form, botão sem confirmação)?
- Cookies são `SameSite=Lax/None` (enviados no iframe cross-site)?
- Não há framebuster JS (`top !== self`)?
- Não exige reautenticação/step-up?

Se a ação exige confirmação explícita/2FA, o impacto cai.

## 4. Variantes

- **Double clickjacking** (WakaTime #3287060): exige dois cliques encadeados
  (OAuth authorize). O atacante prepara a UI para o 2º clique cair no botão
  sensível.
- **UI redressing com CSS** (GitLab RDoc #662287): HTML injetado cobre a página
  com um "modal de login" falso apontando para o atacante.
- **Frame-jumping/postMessage** em formulários (Marketo/HackerOne #207042).
- **Cursorjacking** / **drag-and-drop** para contornar cliques.

## 5. Impacto e severidade

| Ação enquadrada | Severidade |
|---|---|
| Mudar e-mail/senha, autorizar OAuth, admin | High/Critical |
| Doação, curtir, seguir, postar | Medium |
| Página sem ação sensível | Low (não reportar) |

## Evidência mínima (`record_finding`)

- `url` da página sensível + headers ausentes (`X-Frame-Options`/CSP).
- `evidence`: HTML de iframe que renderiza a página + descrição do clique que
  realiza a ação.
- `control_evidence`: outra página do mesmo site **com** `DENY` (mostra que o
  padrão é proteger) ou a ação exigindo confirmação.
- `impact`: qual ação muda estado.

## Cobertura (`record_coverage`)

- `headers` — `X-Frame-Options`/`frame-ancestors` presentes?
- `frameavel` — renderiza em iframe?
- `acao` — ação sensível de 1 clique?
- `samesite` — cookie enviado no contexto cross-site?
- `variante` — double clickjacking / UI redressing?

## Falsos positivos e kill signals

- Página frameável **sem** ação sensível → não é achado.
- `frame-ancestors`/`X-Frame-Options` presentes (mesmo que só em algumas rotas).
- Ação exige **step-up/2FA** ou confirmação explícita.
- Cookies `SameSite=Strict` impedem a requisição autenticada no iframe.
- Framebuster JS ativo.
- Header ausente mas a página **não** renderiza (XFO via proxy/edge).

## Orçamento e parada

- Cheque headers primeiro; só teste iframe em página com ação sensível.
- Sem ação sensível de 1 clique, registre `low` e siga.
- A prova visual é do operador; documente o HTML e a limitação.
