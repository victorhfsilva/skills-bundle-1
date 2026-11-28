---
title: Information Disclosure — Metodologia e etapa de fuzzing
tags: [info, disclosure, metodologia, fuzzing, wordlists, recon, triagem]
upstream: hexbrainai.com class=INFO&weakness=Information+Disclosure (HackerOne #268382, #221869, #816888, #1365076, #702784)
---

# Information Disclosure — metodologia e etapa de fuzzing

> Information disclosure raramente é "um bug". É o **resultado de recon**: um
> arquivo que não devia estar público, um endpoint que serializa demais, um
> debug ligado, um bucket aberto. A etapa de fuzzing é o coração da caçada —
> depois dela, cada skill de tecnologia aprofunda o achado.

## Quando usar

- Primeiro passo de qualquer caçada de disclosure (`--focus info`).
- Você tem um alvo web e quer mapear o que está exposto.
- Antes de aprofundar: o fuzzing diz **onde** olhar; as skills de tecnologia
  dizem **o que** explorar.

## 1. Escopo e preparação

```bash
export TARGET=http://target.local
export TARGET_PATH=/tmp/evidences/target
mkdir -p $TARGET_PATH
export UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/124 Safari/537.36"
```

Salve **toda** resposta em disco: o achado é o corpo literal (a prova), não o
"parece que existe".

## 2. Meta-informações (sempre primeiro, custo ~0)

```
/robots.txt   /sitemap.xml   /security.txt   /humans.txt
/.well-known/security.txt   /.well-known/openid-configuration
```

Examine também as **meta tags** e comentários HTML: versões de software, hosts
internos, autores, caminhos de build.

## 3. Tecnologias (define as wordlists seguintes)

```bash
whatweb $TARGET
wafw00f $TARGET
# e o header Server / X-Powered-By / cookies de framework
```

A stack decide as wordlists de framework (seção 8) e as extensões (seção 4).

## 4. Fuzzing de diretórios e extensões

```bash
feroxbuster -u $TARGET -w big.txt -a "$UA" --scan-dir-listings \
  -o $TARGET_PATH/dirs.txt

feroxbuster -u $TARGET -w common.txt -x php,html,js,bak,txt,env,zip,xml,db,old,backup,log,sql,md,conf -E -B -g \
  -t 100 -a "$UA" -o $TARGET_PATH/ext.txt
```

Escolha as extensões pela stack (PHP: `php,phtml,inc,bak,old,env,zip,sql`;
.NET: `asp,aspx,config,axd`; Java: `jsp,do,action,properties,yml`).

**Extensões por categoria** (use no `-x` / Intruder):

| Categoria | Extensões |
|---|---|
| Bancos | `.sql .db .sqlite` |
| Compactados | `.zip .tar .gz .tgz .rar` |
| Backup/temp | `.bak .backup .old .orig .save .swp .swo .tmp .temp ~ .DS_Store Thumbs.db` |
| Documentos | `.doc .docx .xls .xlsx .ppt .pptx .pdf .csv .odt .rtf .md` |
| Sourcemaps | `.js.map .css.map .map .chunk.js.map .bundle.js.map` |

## 5. Crawling e extração de URLs

```bash
katana -u $TARGET -d 10 -jc -kf all -aff -silent | anew $TARGET_PATH/crawl.txt
katana -u $TARGET -jc -kf all -d 5 -em js | sort -u      # só JS (endpoints/keys/maps)
```

Consolide as URLs do fuzzing + crawling, normalize com `uro`:

```bash
cat $TARGET_PATH/*.txt | grep -oE "https?://[^ '\"]+" | anew $TARGET_PATH/urls.txt
uro -i $TARGET_PATH/urls.txt -o $TARGET_PATH/clean.txt
```

## 6. Parâmetros

```bash
arjun -i $TARGET_PATH/clean.txt -oT $TARGET_PATH/params.txt
arjun -u "$TARGET/admin/create.php"          # repita em URLs interessantes
```

## 7. Wordlists por tecnologia (arquivos de configuração)

Aplique o fuzzing (Intruder/feroxbuster/ffuf) com a lista da stack detectada:

| Stack | Alvos principais |
|---|---|
| Env (genérico) | `.env`, `.env.local`, `.env.production`, `.env.bak`, `.env.swp`, `.env~`, `.env.json` |
| Docker | `docker-compose.yml`, `Dockerfile`, `.dockerignore`, `.docker/config.json` |
| Node/JS | `package.json`, `package-lock.json`, `.npmrc`, `.babelrc`, `.eslintrc`, `webpack.config.js`, `.vite.config.js` |
| Python | `requirements.txt`, `Pipfile`, `pyproject.toml`, `poetry.lock`, `setup.py`, `.pypirc` |
| PHP | `composer.json`, `composer.lock`, `.env`, `artisan`, `.phpunit.xml` |
| Java/Spring | `application.properties`, `application.yml`, `application-prod.yml`, `logback.xml`, `pom.xml`, `.mvn/*` |
| .NET | `web.config`, `appsettings.json`, `appsettings.Production.json`, `launchSettings.json` |
| Go/Rust | `go.mod`, `go.sum`, `Cargo.toml`, `Cargo.lock` |
| Ruby/Rails | `Gemfile`, `config/database.yml`, `config/master.key`, `config/credentials.yml.enc` |
| IaC/K8s/CI | `terraform.tfstate`, `terraform.tfvars`, `values.yaml`, `.gitlab-ci.yml`, `Jenkinsfile`, `.github/workflows/*` |
| Cloud | `.aws/credentials`, `firebase.json`, `.firebaserc`, `cloudbuild.yaml`, `serverless.yml` |
| Chaves | `id_rsa`, `id_ed25519`, `*.pem`, `*.key`, `server.crt`, `.ssh/authorized_keys` |

## 8. Wordlists por framework e por superfície

| Superfície | Caminhos-âncora |
|---|---|
| WordPress | `wp-config.php.bak`, `wp-content/debug.log`, `xmlrpc.php`, `wp-json/` |
| Joomla/Drupal | `configuration.php~`, `sites/default/settings.php`, `CHANGELOG.txt` |
| Magento | `app/etc/env.php`, `app/etc/local.xml`, `var/log/`, `var/report/` |
| Laravel | `storage/logs/laravel.log`, `_ignition/`, `telescope/`, `horizon/`, `.env` |
| Symfony | `_profiler/`, `_wdt`, `config/`, `var/log/dev.log` |
| Django | `__debug__/`, `admin/`, `static/admin/`, `api/schema/` |
| Spring | `actuator/env`, `actuator/heapdump`, `actuator/configprops`, `actuator/logfile` |
| Jenkins/GitLab | `jenkins/script`, `jenkins/credentials/`, `gitlab/admin`, `/api/v4/` |
| Docs internas | `README.md`, `CHANGELOG.md`, `docs/`, `api-docs`, `swagger.json`, `openapi.yaml` |
| VCS exposto | `.git/config`, `.git/HEAD`, `.git/logs/HEAD`, `.svn/wc.db`, `.hg/hgrc` |
| Diagnóstico | `phpinfo.php`, `server-status`, `metrics`, `debug/vars`, `health`, `.well-known/` |
| Painéis admin | `/admin`, `/manager/html`, `/console`, `/cpanel`, `/_profiler` |

## 9. Cheatsheet rápido de fuzzing

| Objetivo | Comando |
|---|---|
| Diretórios | `feroxbuster -u $TARGET -w big.txt -a "$UA"` |
| Múltiplas extensões | `feroxbuster -u $TARGET -w w.txt -x php,bak,env,zip,sql` |
| Backup/env | `feroxbuster -u $TARGET -w sensitive.txt -x bak,old,zip,tar,gz,inc,sql` |
| Parâmetros GET | `wfuzz -z file,params.txt -u "$TARGET/x?FUZZ=1" --hc 404` |
| Filtrar ruído | `-C 404 --filter-size <N>` / `--exclude-length <N>` |
| Autenticado | `-b "session=..."` ou `-H "Authorization: Bearer ..."` |
| Proxy (Burp) | `--proxy http://127.0.0.1:8080` |

> `ffuf -u http://$TARGET/FUZZ -w common.txt -e .bak,.env,.zip,.sql -c -t 100 -o f.csv -of csv`
> → extraia URLs: `grep -v ",403," f.csv | awk -F',' '{print $2}' | anew urls.txt`.

## 10. Triagem: o que vale reportar

Depois do fuzzing, classifique cada hit:

| Hit | Veredito |
|---|---|
| `.env`/`wp-config.php.bak`/`web.config` com segredos | **Crítico** (credenciais) |
| `.git/` acessível (config/HEAD/objects) | **Alto** (source + segredos no histórico) |
| `actuator/heapdump`, `_profiler`, `__debug__` | **Alto** (segredos em memória/env) |
| `metrics`/`server-status` com dados internos | **Médio** (recon p/ próximo passo) |
| Sourcemap de app | **Médio/Baixo** (endpoints, chaves, lógica) |
| Diretório de uploads listável | **Médio** (PII de outros usuários) |
| 403/401 | **Não é achado** (sem conteúdo) |
| Página genérica de erro sem dados | **Não é achado** |

## Evidência mínima (`record_finding`)

- `endpoint` + método + status; **corpo literal** (ou trecho) que prova o
  vazamento — não a URL "que existe".
- `control_evidence`: a mesma URL com caminho 404/inexistente, provando que o
  conteúdo é específico (não um SPA fallback que devolve 200 para tudo).
- `confidence`: `high` se o dado sensível aparece no corpo; `medium` se é
  apenas metadado/fingerprint.
- Redija segredos reais: mostre o **tipo** e o mínimo suficiente.

## Cobertura (`record_coverage`)

- `meta` — robots/sitemap/security.txt lidos?
- `dirs` / `ext` — fuzzing de diretórios e extensões rodado?
- `crawl` — crawling/URLs coletadas?
- `params` — parâmetros enumerados?
- `wordlists-stack` — lista da tecnologia aplicada?
- `triagem` — hits classificados?

## Falsos positivos e kill signals

- SPA que responde **200 para qualquer path** (fallback) → confirme com um path
  aleatório (`/zzz-nao-existe-93471`); se retornar o mesmo HTML, não é achado.
- `.git/config` que existe mas retorna 403/404 no `HEAD` → não é exposição.
- `metrics` público só com contadores genéricos → baixo/informativo.
- `.env` que na verdade é a página de erro (mesmo tamanho do 404).
- Listagem de diretório só com arquivos já linkados publicamente.

## Orçamento e parada

- Meta + tecnologia + dirs/ext: ~30 requisições; faça antes de tudo.
- Aprofunde **um** hit promissor com a skill de tecnologia correspondente; não
  tente explorar 20 arquivos ao mesmo tempo.
- Se o fuzzing só trouxe 404/403, registre a cobertura negativa e passe para
  `disclosure-api-e-json-endpoints` (a superfície que o fuzzing não cobre).
