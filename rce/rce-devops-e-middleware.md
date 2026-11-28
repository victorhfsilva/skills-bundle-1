---
title: RCE — DevOps, middleware e painéis expostos
tags: [rce, jenkins, flink, kubernetes, ingress, elasticsearch, painless, graphql, github-enterprise, mobileiron, rdoc]
upstream: hexbrainai.com (HackerOne #768266 Jenkins, #1418891 Flink, #455645 K8s, #2701701 Ingress-nginx, #3694007 Elasticsearch, #3782701 GraphQL sift, #2325023 GitHub Enterprise, #983548 MobileIron, #2438265 RDoc)
---

# RCE — DevOps, middleware e painéis expostos

> Uma fatia enorme de RCE em bug bounty não é no app, é na **infra que fica de
> pé**: Jenkins com `/script`, Flink com upload de jar, K8s API sem auth,
> Elasticsearch com Painless, painéis de appliance. Muitas vezes é
> **não autenticado** e vira Critical imediato.

## Quando usar

- Recon encontra serviços: Jenkins, Apache Flink, Kubernetes API, Ingress-nginx,
  Elasticsearch/OpenSearch, GitHub Enterprise, MobileIron, Grafana, Solr, Kibana,
  Argo CD, Jenkins `/script`.
- Você tem acesso a um painel que executa código (script console, job, jar).
- Há um endpoint que aceita **script/query** e roda em engine (Painless, `$where`,
  SpEL).

## 1. Jenkins `/script` (Groovy console)

DoD #768266: Jenkins público com `/script` habilitado → Groovy console → RCE.
Prova: rodar `"ls /".execute().text` ou `println "id".execute().text`.

```groovy
def p = "id".execute(); println p.text
```

Sinal: `/script`, `/manage`, `/scriptText` sem auth. Mitigação: auth + 2FA.

## 2. Apache Flink (upload de jar / plan)

Aiven #1418891: `POST /jars/upload` + `/jars/{id}/run` (ou `/jars/{id}/plan`)
executa código no cluster. O atacante sobe um jar com `main` que abre reverse
shell, dispara via API. Prova: job aparece na UI + callback.

```http
POST /jars/upload  (multipart jar)
POST /jars/{jar_id}/run
```

## 3. Kubernetes API sem autorização

Snapchat #455645: API K8s interna exposta sem auth → `cluster-admin` → rodar
pods/jobs arbitrários e obter credenciais internas.

```bash
kubectl --server=https://ALVO:6443 --insecure-skip-tls-verify get pods
# criar pod com hostPath para escapar, ou usar o SA token
```

Sinal: `6443/8080` respondendo sem 401; `kubelet` `10250`. Ver `hunt-k8s` no
repositório principal para o método completo.

## 4. Ingress-nginx path injection

Kubernetes #2701701: injeção no **path parameter** do Ingress-nginx. O controller
monta regras a partir do path; input malicioso injeta diretiva → efeito no proxy
(redirect/RCE de config dependendo da versão).

## 5. Elasticsearch Painless / GraphQL `$where`

- HackerOne #3694007: `sort_query` do `Query.search` (GraphQL) aceitava
  `script.source` Painless → execução de script por documento. Prova: script
  `doc["_seq_no"].value` mudando a ordem, e compilação diferencial.
- Mozilla #3782701: argumento `filter` com **sift `$where`** (JS) no GraphQL →
  RCE não autenticado no Taskcluster web-server.

Sinal: parâmetros que viram query/script de engine (`sort_query`, `filter`,
`script`, `$where`, SpEL). Prova: script que lê campo e altera resultado, ou
OOB.

## 6. GitHub Enterprise / appliance

GitHub Enterprise #2325023 (CVE-2024-1359): command injection no **Management
Console** (proxy HTTP) → SSH admin. MobileIron #983548: RCE não autenticado com
bypass de WAF.

Sinal: painel de administração do appliance acessível; campos de config
(proxy/hostname) que viram comando. Confirme versão e CVE.

## 7. RDoc / bibliotecas de build

RDoc #2438265 (CVE-2024-27281): `.rdoc_options` como YAML → object injection →
RCE (ver `rce-deserialization`). Sinal: pipeline que roda `rdoc`/gera docs a
partir de input.

## 8. Provar execução na infra

| Alvo | Prova |
|---|---|
| Jenkins | saída de `id` no `/script` |
| Flink | job novo + callback reverse shell |
| K8s | `get pods` como cluster-admin / pod criado |
| Elasticsearch | script executa e altera resultado |
| GraphQL sift | `$where` executa (OOB/time) |
| Appliance | comando/efeito no painel |

## Evidência mínima (`record_finding`)

- `service` + `version` + `endpoint` do painel/API.
- `evidence`: saída de `id`/`get pods`/job criado, ou callback.
- `control_evidence`: requisição sem auth retornando 401 (mostra que o acesso é
  indevido) ou baseline antes da ação.
- `auth_state`: `unauthenticated` / `authenticated-low-priv`.

## Cobertura (`record_coverage`)

- `servico` — qual middleware?
- `auth` — sem auth / baixo privilégio?
- `execucao` — `id`/job/pod/script confirmado?
- `versao` — vulnerável confirmada?
- `contexto` — usuário/cluster/namespace.

## Falsos positivos e kill signals

- Painel exposto mas **somente leitura** (sem `/script`, sem run).
- K8s API responde `401/403` (auth presente).
- Elasticsearch com scripting **desabilitado** (`script.allowed_types: none`).
- Flink sem permissão de upload/run para o usuário.
- Versão corrigida do CVE (confirme antes de afirmar).

## Orçamento e parada

- Confirme versão/auth antes de explorar; muitos painéis são honeypots/iscas.
- Prova mínima: `id`/`get pods`/job; não escale para persistência.
- Se o serviço exige credencial que você não tem, registre e siga.
