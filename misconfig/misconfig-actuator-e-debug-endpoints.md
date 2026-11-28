---
title: Misconfig — Actuator, debug e endpoints de diagnóstico
tags: [misconfig, spring, actuator, heapdump, env, pprof, cortex, phpdebugbar, debug, exposicao]
upstream: hexbrainai.com (HackerOne #838635/#862589 LY Spring Actuator, #1883806 Uber PhpDebugBar, #1258871 Shopify Cortex pprof)
---

# Misconfig — actuator, debug e endpoints de diagnóstico

> Frameworks expõem endpoints de diagnóstico que **não deveriam** estar no
> público. `heapdump` despeja memória (credenciais/tokens), `env` mostra variáveis
> (segredos), `pprof`/debug bar vazam estado. A prova é o dado sensível no corpo.

## Quando usar

- Stack Java/Spring Boot, Go, PHP (Laravel/DebugBar), Node com `/debug`.
- Recon encontrou `/actuator`, `/debug`, `/pprof`, `/metrics`, `/_debugbar`.
- Você quer escalar de info-disclosure para ATO via credenciais vazadas.

## 1. Spring Boot Actuator

Caminhos comuns (incluindo **custom path**, que foge do scanner — LY #862589):

```
/actuator
/actuator/env
/actuator/heapdump
/actuator/health
/actuator/mappings
/actuator/configprops
/actuator/beans
/actuator/loggers
/actuator/threaddump
```

```bash
curl -s https://ALVO/actuator | jq .
curl -s https://ALVO/actuator/env | jq .
curl -s -o heap.hprof https://ALVO/actuator/heapdump
```

`/env` mostra variáveis de ambiente (senhas, tokens, URLs internas). `/heapdump`
é um dump HPROF: extraia strings e procure credenciais/tokens.

```bash
strings heap.hprof | grep -iE 'password|token|secret|aws_|jdbc:|Authorization' | head
```

LY #838635/#862589: `heapdump`+`env` expostos → credenciais de admin, tokens,
cookies → **potencial takeover** de contas oficiais. Severidade Critical.

## 2. Go pprof / métricas

Shopify Cortex #1258871: `/config`, `/debug/pprof/`,
`/debug/pprof/cmdline?debug=1` sem auth → info disclosure (cmdline revela
flags/segredos).

```
/debug/pprof/
/debug/pprof/cmdline
/debug/pprof/goroutine?debug=1
/metrics
/config
```

## 3. PHP DebugBar / Ignition / profiler

Uber #1883806: PhpDebugBar ligado em produção → credenciais → login admin.

```
/_debugbar
/_debugbar/open
/index.php?_debugbar
```

Laravel Ignition (`/index.php/_ignition/health-check`, `execute-solution`) e
Symfony profiler (`/_profiler`, `/_wdt`) seguem a mesma lógica: **debug em
produção**.

## 4. Escalar para impacto

| Endpoint | Dado | Impacto |
|---|---|---|
| `/actuator/heapdump` | tokens/senhas em memória | ATO / Critical |
| `/actuator/env` | env vars, segredos | ATO / Critical |
| `/actuator/mappings` | rotas internas | recon |
| `pprof/cmdline` | flags, segredos | info |
| `_debugbar` | credenciais, SQL, sessão | High/Critical |

Use o segredo **uma vez** para provar o acesso (login), sem exfiltrar em massa.

## Evidência mínima (`record_finding`)

- `endpoint` exato (incluindo custom path) e o método.
- `evidence`: trecho **mínimo** do dado sensível (chave mascarada) que comprova a
  exposição; para heapdump, a linha com o segredo.
- `control_evidence`: outro endpoint do actuator protegido (401/403) ou o mesmo
  caminho sem o prefixo custom.
- `impact`: o que o segredo permite (ex.: login admin).

## Cobertura (`record_coverage`)

- `endpoint` — quais caminhos expostos?
- `auth` — sem auth / auth quebrada?
- `dado` — segredo/token presente?
- `impacto` — ATO/admin alcançável?
- `custom-path` — path fora do padrão testado?

## Falsos positivos e kill signals

- `/actuator/health` público → normal, não é falha.
- `/actuator` responde mas os endpoints sensíveis estão **desabilitados**
  (`management.endpoints.web.exposure.include` restrito).
- `heapdump` vazio/sem segredos.
- `_debugbar` presente mas sem dados de produção.
- Erro 401/403 nos endpoints sensíveis.

## Orçamento e parada

- Teste `/actuator`, `/env`, `/heapdump`, `pprof` primeiro; são os de maior
  impacto.
- Um segredo que loga em admin basta; não baixe heapdumps repetidamente.
- Mascare segredos na evidência; nunca cole o dump inteiro.
