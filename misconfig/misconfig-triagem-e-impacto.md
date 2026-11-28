---
title: Misconfig — Triagem, impacto e disciplina de report
tags: [misconfig, triagem, severidade, impacto, ruido, best-practice, cvss, evidencias]
upstream: hexbrainai.com (classe CONF), core-triage-validation.md, core-evidence-hygiene.md, core-report-writing.md
---

# Misconfig — triagem, impacto e disciplina de report

> Misconfig é a classe onde mais se reporta **best-practice sem impacto** e se
> perde N/A. Esta skill decide: isso é falha explorável ou ruído? Qual a
> severidade real? Como provar sem exagerar?

## Quando usar

- Antes de escrever qualquer report de misconfig.
- Quando o achado é "header ausente", "versão exposta", "SPF ausente" e você
  precisa decidir se vale.
- Para classificar severidade e montar impacto honesto.

## 1. Gate: achado vs. ruído

Pergunte, nesta ordem:

1. Qual o **ativo** e a **configuração** exata?
2. Existe **impacto concreto** (dado, ação, takeover, spoof entregue)?
3. O impacto é **atribuível** ao alvo (não a terceiro)?
4. Você **demonstrou** o efeito (não só a ausência)?
5. Reproduz de forma **estável**?

Sem impacto (2) + demonstração (4), não é achado — é observação.

## 2. Tabela de severidade (CONF)

| Achado | Severidade típica |
|---|---|
| Subdomain takeover servindo login/OAuth | High/Critical |
| Cache poisoning de conteúdo (XSS/redirect) | High |
| Cache deception de dado autenticado | High/Critical |
| CORS com credentials + PII/token | High/Critical |
| Actuator `heapdump`/`env` com segredo → ATO | Critical |
| API sem auth lendo/escrevendo dado alheio | Critical |
| Verificação de e-mail bypass → conta de terceiro | High/Critical |
| Clickjacking em ação sensível (1 clique) | High |
| postMessage/Referer vazando token | High/Critical |
| SPF/DMARC ausente **com spoof entregue** | Medium/High |
| Confluence/painel interno exposto | Medium/High |
| Endpoint não logado (enumeração silenciosa) | Medium |
| Introspecção GraphQL sozinha | Low/Informativo |
| HSTS/CAA ausentes sem MitM | Informativo |
| TRACE habilitado sem vetor | Low |

## 3. O que é best-practice (não reportar)

- Ausência de `CAA`, `HSTS` (sem MitM), `X-Content-Type-Options` isolado.
- `Server`/versão expostos sem CVE aplicável.
- `Access-Control-Allow-Origin: *` em conteúdo público.
- SPF/DMARC ausente **sem** prova de entrega.
- Página frameável **sem** ação sensível.
- Introspecção GraphQL sem exploração.
- "Falta rate limit" sem impacto (a menos que proteja login/OTP — ver
  `hunt-brute-force`).

## 4. Prova com disciplina

- **Baseline** vs. **gatilho**: mostre o estado normal e o desviado.
- **Canário** único (`misconf-93471`) para atribuir o efeito.
- **Control**: um ativo irmão protegido, para provar que o desvio é a falha.
- Redija segredos (ver `core-evidence-hygiene.md`): um trecho basta.
- Não exfiltre em massa (Confluence inteiro, heapdump repetido, dumps de API).

## 5. Título e impacto (fórmula)

```
<classe> em <ativo> permite <impacto>
```

Exemplos:

- "Subdomain takeover em `brand.alvo.com` (CNAME unbounce órfão) permite servir
  login falso e roubar cookies"
- "CORS com credenciais em `/api/me` permite ler PII de qualquer usuário"
- "Actuator `/heapdump` exposto permite extrair tokens e assumir contas admin"
- "API `/api/sessions` sem autenticação permite ler e apagar histórico de
  qualquer usuário"

Impacto: o que o atacante **obtém/faz**, não "poderia comprometer".

## 6. Cadeia (quando pontua mais)

Misconfig costuma ser elo de cadeia:

```
subdomain takeover → OAuth redirect_uri → roubo de código → ATO
CORS → leitura de token → ATO
actuator heapdump → credencial admin → RCE
email verification bypass → conta corporativa → SSO
cache poisoning → XSS → sessão de admin
```

Documente cada elo; o impacto é o final. Ver skills específicas.

## Evidência mínima (`record_finding`)

- `gate`: as 5 perguntas respondidas.
- `evidence`: estado observado + impacto demonstrado.
- `control_evidence`: baseline/proteção irmã.
- `severity` + `cvss` justificado.
- `cleanup`: o que foi revertido/removido (ex.: canário de takeover).

## Cobertura (`record_coverage`)

- `impacto` — concreto e demonstrado?
- `atribuicao` — é do alvo?
- `baseline`/`control` — presentes?
- `higiene` — segredos redigidos?
- `cleanup` — artefatos removidos?

## Falsos positivos e kill signals

- "Header ausente" sem efeito → best-practice.
- `X-Cache: MISS` tratado como cacheável.
- Subdomínio com CNAME **ativo** → não é takeover.
- `Allow-Origin: *` sem credentials em dado público.
- SPF ausente mas e-mail cai em spam.
- Introspecção/`Server` sem exploração.
- Canário servido mas não pelo alvo (você testou seu próprio host).

## Orçamento e parada

- Gate de 5 perguntas antes de escrever: economiza N/A.
- Sem impacto demonstrado, rebaixe para observação e siga.
- Prove o mínimo necessário; não amplie o dano para "melhorar" o report.
