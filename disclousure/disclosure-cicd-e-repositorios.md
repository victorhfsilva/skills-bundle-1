---
title: Information Disclosure — CI/CD, logs e repositórios
tags: [info, disclosure, github, gitlab, travis, ci, logs, secrets, git-exposed, osint]
upstream: hexbrainai.com class=INFO (HackerOne #496937, #2915647, #472651, #397527, #1785145, #676212, #2937622, #268382)
---

# Information Disclosure — CI/CD, logs e repositórios

> Tokens vivem em lugares que ninguém pensa em limpar: **logs de build**
> (Travis/GitHub Actions/Jenkins), **repositórios públicos** (org/forks/gists),
> **`.git` exposto** no site, e **artefatos de release** (zip/APK com config).
> Um token vazado costuma valer mais que o próprio alvo.

## Quando usar

- A org tem GitHub/GitLab público, CI (Travis, Actions, CircleCI, Jenkins).
- O site expõe `.git/` (teste sempre — ver seção 3).
- Há apps mobile/releases com config embutida.

## 1. Logs de CI (a fonte mais subestimada)

Casos: GitHub token em logs do Travis (#496937), Netlify token em logs da
Mozilla (#2915647), private key "tron" em log (#472651).

```bash
# busque segredos em logs de build públicos
curl -s "https://api.github.com/repos/ORG/REPO/actions/runs?per_page=100" \
  | jq -r '.workflow_runs[].logs_url'
# Travis
curl -s "https://api.travis-ci.org/repos/ORG/REPO/builds" | jq -r '.[].id'
```

Padrões a grepar nos logs: `token`, `secret`, `password`, `AKIA`, `ghp_`,
`xox[baprs]-`, `BEGIN PRIVATE KEY`, `--password`, `docker login -p`,
`aws_secret_access_key`.

> Sempre teste se o token achado **funciona** (uma chamada) antes de reportar —
> token expirado não é achado.

## 2. Repositórios públicos e orgs

```bash
# org: repos, gists, forks, membros
gh repo list ORG --limit 200
gh gist list
# histórico (segredos removidos no HEAD ainda vivem no commit)
git clone --mirror https://github.com/ORG/REPO && cd REPO.git
git log -p --all | grep -iE "AKIA|ghp_|password|secret|api_key" | head
```

Casos: repositórios de triage teams com relatórios privados (#2937622), token de
Jira exposto (#1785145), secrets de Slack (#397527). Inclua **forks**, **branches
antigas**, **issues/PRs**, **wiki** e **releases** (zip com `.env`).

## 3. `.git` exposto no site (teste sempre)

```bash
# detector rápido
curl -s -o /dev/null -w '%{http_code}' "https://ALVO/.git/config"   # 200 = suspeito
curl -s "https://ALVO/.git/HEAD"                                    # "ref: refs/heads/main"
```

Dump e reconstrução:

```bash
git-dumper https://ALVO/.git/ ./dump
cd dump && git log --oneline --all && git checkout . && grep -rE "AKIA|secret|password" .
```

Só `/.git/config` acessível já mostra remotes/URLs internas; se `HEAD`+`objects`
acessíveis, você reconstrói o **source inteiro**. Verifique também `.svn/`,
`.hg/`, `.bzr/` (wordlists na skill de fuzzing).

## 4. Artefatos de release (zip/APK/Electron)

Baixe releases e descompacte:

```bash
unzip app-release.zip -d rel && grep -rE "AKIA|AIza|secret|password|\.env" rel/
apktool d app.apk && grep -rE "api_key|secret|token|https?://" app/smali | head
```

Caso Grab (#397527): zip de app Electron com config → Slack token → canais
internos. Caso Reverb (#351555): `CloudinaryFacade.java` com api secret no APK.

## 5. Config em repositório (forks/gists/CI vars)

- `.github/workflows/*.yml` com `env:` contendo segredos.
- `.gitlab-ci.yml`, `Jenkinsfile` com credenciais.
- `terraform.tfstate` (contém valores em claro), `values.yaml`, `.env` commitado.

## Fuzzing desta superfície

```bash
# .git/.svn/.env e configs em qualquer host do escopo
cat urls.txt | httpx -silent -path /.git/config -mc 200 -ms "[core]" | anew git_exposed.txt
feroxbuster -u $TARGET -w vcs-and-config.txt   # .git/.svn/.hg/.env/web.config
# org no GitHub
for r in $(gh repo list ORG --limit 100 --json name -q '.[].name'); do
  gh api "repos/ORG/$r/contents" >/dev/null 2>&1 && echo "$r"
done
```

Wordlists: `.git` paths, `env`, `ci-config`, `cloud-config` (ver skill de
fuzzing).

## Evidência mínima (`record_finding`)

- `evidence`: o trecho do log/arquivo com o segredo (redigido) **e** a prova de
  que ele funciona (resposta de API autenticada, repo privado acessível).
- `control_evidence`: a chamada **sem** o token retorna 401, provando o acesso.
- `confidence`: `high` com uso comprovado; `medium` se o segredo está exposto
  mas não foi validado.

## Cobertura (`record_coverage`)

- `ci-logs` — logs de build grepados?
- `repos` — org/forks/gists/histórico revisados?
- `git-exposed` — `.git`/`.svn` testado no host?
- `artefatos` — releases/APK inspecionados?
- `token-valido` — segredo testado?

## Falsos positivos e kill signals

- Token **expirado/rotacionado** → teste antes; se 401, não é achado.
- Segredo de **exemplo** em docs (`AKIAIOSFODNN7EXAMPLE`) → não é achado.
- Repositório público **intencional** sem segredo → não é achado.
- `.git/config` 200 mas `HEAD`/`objects` 404 → exposição mínima (só remote);
  classifique como baixo, se reportar.
- Credencial de **conta de teste** sua → não é vazamento.

## Orçamento e parada

- `.git` + grep de logs de CI: baratos, faça primeiro.
- Prove **um** token de ponta a ponta (uma chamada autenticada) em vez de listar
  10 segredos.
- Se nada estiver exposto, registre a cobertura negativa e vá para debug/monitoramento.
