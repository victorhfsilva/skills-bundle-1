---
title: Information Disclosure — Debug, actuator e monitoramento
tags: [info, disclosure, actuator, heapdump, debug, grafana, jenkins, metrics, airflow, druid, phpinfo]
upstream: hexbrainai.com class=INFO (HackerOne #663628, #231460, #702784, #1365076, #1083543, #2828271, #2473173, #268382)
---

# Information Disclosure — debug, actuator e monitoramento

> Endpoints de operação (health, metrics, profiler, actuator, dashboards) não
> foram feitos para o público. Quando expostos, entregam **env vars, segredos,
> heap com credenciais, logs com senhas** e, às vezes, RCE-adjacent
> (`jolokia`, `jenkins/script`).

## Quando usar

- Stack Java/Spring (Actuator), Django (debug), Laravel/Symfony (profiler),
  Jenkins/Grafana/Druid/Airflow, ou qualquer app com `/metrics`, `/health`.
- O fuzzing de diagnóstico (skill de fuzzing, seção 8) retornou 200.

## 1. Spring Boot Actuator

```bash
for p in actuator actuator/env actuator/configprops actuator/heapdump \
         actuator/logfile actuator/jolokia actuator/mappings actuator/beans; do
  echo "== $p"; curl -s -o /dev/null -w '%{http_code}\n' "https://ALVO/$p"
done
```

- `actuator/env` → variáveis de ambiente (DB, keys). `configprops` → config.
- `actuator/heapdump` → **baixe** e extraia segredos:

```bash
strings heapdump | grep -iE "password|secret|jwt|bearer|token|credential|jdbc|postgres|redis" \
  | grep -v "^#\|Copyright\|License\|import " | sort -u | head -50
```

- `actuator/jolokia` → JMX; `exec` pode levar a RCE (fora do escopo de
  disclosure, mas registre). `actuator/logfile` → logs.
- `actuator/shutdown`/`restart` → DoS; não acione.

## 2. Django / Laravel / Symfony / Rails

| Framework | Endpoint | O que vaza |
|---|---|---|
| Django (DEBUG=On) | `/__debug__/`, erro 500 | settings, env, SQL, paths |
| Laravel | `/_ignition/`, `storage/logs/laravel.log`, `telescope/` | APP_KEY, env, requests |
| Symfony | `/_profiler/`, `_wdt` | config, queries, tokens |
| Rails | `/rails/info`, `/rails/info/properties` | versão, env |

Caso #1083543: **debug mode** expôs AWS keys, SMTP, DB, Django secret.

## 3. Dashboards e consoles de monitoramento

Casos: Grafana com múltiplos dashboards (#663628), Jenkins aberto (#231460),
Druid Monitor (#702784), métricas Wavecell (#1365076), logs de Airflow com
senhas/fernet key (#2828271), logs internos via endpoint (#2473173).

- **Grafana**: `/login` com `admin/admin`, dashboards com datasources e queries
  (podem conter credenciais e painéis internos). `/api/datasources`.
- **Jenkins**: `/script` (Groovy = RCE), `/credentials/`, `/computer/`,
  `/api/json` (jobs, builds), `/user/<u>/api/xml` (e-mail — caso Homebrew).
- **Druid**: `/druid/index.html`, `/status`, `/datasources` (dados crus).
- **Airflow**: UI e logs de DAG com `password`/`fernet key` em claro.
- **Prometheus/Grafana/metrics**: `/metrics` com labels internos, versões.

## 4. phpinfo / server-status / info pages

```bash
for p in phpinfo.php info.php server-status server-info nginx_status stub_status; do
  curl -s -o /dev/null -w "$p %{http_code}\n" "https://ALVO/$p"
done
```

`phpinfo` → env, paths, extensões; `server-status` → hosts, URLs em uso;
`nginx_status` → conexões (recon). Reporte se houver dado interno/segredo.

## 5. `.well-known` e metadados

`/.well-known/openid-configuration`, `/jwks.json` são normais; mas
`/.well-known/` com `security.txt`, `assetlinks.json`, `nodeinfo`, etc., podem
revelar contatos/hosts internos. Registre só o que for sensível.

## Fuzzing desta superfície

```bash
feroxbuster -u $TARGET -w diagnostics.txt -mc 200 -fs 0
# variantes de prefixo (o mesmo endpoint em /manage, /management, /admin, /internal)
for pre in "" manage management admin internal monitoring; do
  curl -s -o /dev/null -w "$pre/actuator/env %{http_code}\n" "https://ALVO/$pre/actuator/env"
done
```

Wordlists: `actuator`, `debug-endpoints`, `admin-panels`, `metrics` (ver skill de
fuzzing).

## Evidência mínima (`record_finding`)

- `evidence`: status + corpo (trecho) com o segredo/versão/config; para heapdump,
  a linha `strings` com a credencial (redigida).
- `control_evidence`: caminho inexistente retorna 404, provando que o endpoint é
  real (não fallback).
- `confidence`: `high` com segredo utilizável; `medium` se só versão/config.

## Cobertura (`record_coverage`)

- `actuator` — endpoints testados?
- `debug-framework` — Django/Laravel/Symfony/Rails?
- `dashboards` — Grafana/Jenkins/Druid/Airflow?
- `info-pages` — phpinfo/server-status?
- `heapdump` — baixado e grepado?

## Falsos positivos e kill signals

- `actuator/health` público retornando `{"status":"UP"}` → normal, não é achado.
- `metrics` com contadores genéricos (sem labels internos) → baixo.
- `phpinfo` com `disable_functions` e sem env sensível → baixo.
- Página 200 de SPA para qualquer path → confirme com path aleatório.
- Versão de framework visível em header → informativo, não é disclosure por si.

## Orçamento e parada

- Checar actuator + debug do framework + um dashboard é rápido; faça por host.
- Se `heapdump` existir, baixe e grep — é o achado de maior valor.
- Não acione `shutdown`/`restart`/`script` (RCE/DoS); registre o acesso e pare.
