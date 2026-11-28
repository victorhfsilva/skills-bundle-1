---
title: Information Disclosure — Servidor, misconfig e arquivos expostos
tags: [info, disclosure, nginx, apache, iis, source-code, backup, directory-listing, web-config, path-traversal]
upstream: hexbrainai.com class=INFO (HackerOne #268382, #850447, #178152, #816888, #509924, #258084)
---

# Information Disclosure — servidor, misconfig e arquivos expostos

> Erros de servidor entregam **código-fonte** (Nginx sem `location ~ \.php`),
> **arquivos de backup/config** (`.bak`, `web.config`, `settings.php`),
> **listagem de diretório** e **path traversal** em features de arquivo.

## Quando usar

- Fuzzing de extensões/backup retornou 200 com conteúdo (skill de fuzzing).
- Stack conhecida (Nginx/Apache/IIS) e há paths de framework.
- Existe feature de import/export/upload que aceita caminho.

## 1. Código-fonte exposto por misconfig

Caso #268382: Nginx mal configurado serviu `config.php` **como download** em vez
de executar. Teste arquivos que o servidor deveria executar:

```bash
for f in index.php config.php settings.php wp-config.php .env web.config; do
  ct=$(curl -sI "https://ALVO/$f" | grep -i content-type)
  echo "$f -> $ct"     # text/plain ou application/octet-stream = fonte vazando
done
```

Sinais: `Content-Type: text/plain`/`application/octet-stream`, ou o corpo começa
com `<?php`/`<%=`. Também vale em `.inc`, `.phtml`, `~` (backup de editor),
`.swp`.

## 2. Arquivos de backup e config

```bash
# gerados por editores/backup
for f in index.php~ index.php.bak index.php.old .index.php.swp config.php.bak \
         wp-config.php.bak web.config.bak settings.php~ appsettings.json.bak; do
  code=$(curl -s -o /dev/null -w '%{http_code}' "https://ALVO/$f"); echo "$code $f"
done
```

- `.env` / `.env.production` → credenciais.
- `web.config`/`appsettings.json` → connection strings, chaves.
- `docker-compose.yml`/`Dockerfile` → env, portas, segredos.
- `terraform.tfstate` → valores em claro.
- `composer.json`/`package.json` → dependências (CVEs) e scripts.

## 3. Listagem de diretório

```bash
for d in uploads/ files/ images/ backups/ logs/ static/ assets/; do
  curl -s "https://ALVO/$d" | grep -qi "Index of" && echo "LISTING $d"
done
```

Listagem expõe arquivos de outros usuários (uploads) e backups esquecidos.
Combine com a skill de storage quando o diretório for de mídia.

## 4. Path traversal em features de arquivo

Caso GitLab workhorse (#850447) e export/import (#178152), Nextcloud WebDAV
(#258084). Teste parâmetros que viram caminho:

```
?file=../../../../etc/passwd
?path=....//....//etc/passwd
?template=..%2f..%2fweb.config
?filename=..%2f..%2f.env
```

Prove com `etc/passwd` (Linux) ou `win.ini` (Windows); se só houver erro
diferente, é blind — use o timing/tamanho como oracle.

## 5. Headers e mensagens verbosas

- `Server`/`X-Powered-By` com versão → CVE mapping.
- Stack trace em 500 (Django/Spring/ASP.NET) → paths, queries, versões.
- `X-Debug-Token`, `X-Runtime` → framework debug ativo.

## Fuzzing desta superfície

```bash
# extensões de backup/fonte
feroxbuster -u $TARGET -w common.txt \
  -x bak,old,orig,save,swp,swo,tmp,inc,~,php~,config,env,zip,sql \
  -mc 200 -fs 0
# listagem
ffuf -u "https://ALVO/FUZZ/" -w dirs.txt -mc 200 -mr "Index of"
# traversal
ffuf -u "https://ALVO/download?file=FUZZ" -w traversal.txt -mr "root:x:0:0"
```

Wordlists: `backup-files`, `source-extensions`, `traversal`, `dirs` (ver skill de
fuzzing).

## Evidência mínima (`record_finding`)

- `evidence`: URL + status + `Content-Type` + trecho literal do conteúdo
  (código/config), com segredos redigidos.
- `control_evidence`: um arquivo inexistente no mesmo diretório retorna 404
  (prova que não é fallback/SPA).
- `confidence`: `high` se o conteúdo é código/config real; `medium` se é só
  listagem sem dado sensível.

## Cobertura (`record_coverage`)

- `fonte-exposta` — `.php`/config servido como texto?
- `backup` — `.bak`/`~`/`swp` encontrados?
- `listing` — "Index of" presente?
- `traversal` — path traversal confirmado?
- `verbose` — stack trace/headers com versão?

## Falsos positivos e kill signals

- `.bak` que retorna o HTML do SPA (fallback 200) → confirme `Content-Type` e
  que o corpo **não** é a home.
- `Index of` de diretório só com assets públicos → não é achado.
- Traversal bloqueado (`400`/`403`) para todos os payloads → sem achado.
- Versão de servidor no header → informativo (não é disclosure sozinho).
- Arquivo de config **sanitizado** (senhas como `***`) → baixo.

## Orçamento e parada

- Fuzzing de backup/fonte por stack é barato e alto retorno; faça cedo.
- Prove **um** arquivo sensível (não liste 20 `.bak` vazios).
- Sem exposição de arquivo, registre e vá para debug (`disclosure-debug-e-monitoramento`).
