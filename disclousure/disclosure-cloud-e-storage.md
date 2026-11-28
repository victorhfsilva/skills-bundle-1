---
title: Information Disclosure — Cloud, buckets e storage
tags: [info, disclosure, s3, gcs, azure-blob, firebase, cloudinary, google-drive, bucket, pii]
upstream: hexbrainai.com class=INFO (HackerOne #1021906, #404822, #351555, #1065041, #2926447, #1064869)
---

# Information Disclosure — cloud, buckets e storage

> Buckets públicos e links "compartilháveis" são a fonte mais direta de PII em
> escala. O padrão: o app referencia um objeto (`https://bucket.s3.../img.jpg`),
> e o **bucket inteiro** é listável ou o objeto é adivinhável (IDs sequenciais).

## Quando usar

- O HTML/JS/mobile referencia S3/GCS/Azure Blob/Cloudinary/Firebase.
- Existem uploads (avatar, anexo, imagem de chat) servidos de um domínio de
  storage.
- Há links de Google Drive/Docs "públicos" em docs/e-mails.

## 1. Descobrir o storage

```bash
grep -rhoE "https://[a-z0-9.-]+\.(s3[.-][a-z0-9.-]+\.amazonaws\.com|storage\.googleapis\.com|blob\.core\.windows\.net|cloudinary\.com|firebaseio\.com|firebasestorage\.googleapis\.com)[^\"' ]*" js/ html/
```

Extraia o **bucket** e teste as três perguntas: listar? ler objeto? escrever?

## 2. S3 — listar e ler

```bash
# listagem pública (caso Shopify Ping #1021906, Slack #404822)
curl -s "https://BUCKET.s3.amazonaws.com/" | head
aws s3 ls s3://BUCKET --no-sign-request

# ler objeto conhecido/adivinhável
curl -sI "https://BUCKET.s3.amazonaws.com/path/obj.jpg"
```

Listagem pública (`<ListBucketResult>`) = disclosure em massa. Sem listagem, mas
objetos adivinháveis (IDs sequenciais, nomes previsíveis) também são achado —
prove lendo **um** objeto de outro usuário (conta de teste A/B).

## 3. GCS / Azure Blob

```bash
# GCS
curl -s "https://storage.googleapis.com/storage/v1/b/BUCKET/o"          # listar
curl -sI "https://storage.googleapis.com/BUCKET/obj"
# Azure Blob (container público)
curl -s "https://ACCOUNT.blob.core.windows.net/CONTAINER?restype=container&comp=list"
```

## 4. Cloudinary / Firebase

- **Cloudinary**: chave `cloud_name:api_key:api_secret` hardcoded (caso #351555)
  → `GET https://api.cloudinary.com/v1_1/<cloud>/usage` e `.../resources/image`
  listam todos os uploads; dá para **apagar/substituir**.
- **Firebase**: `firebaseio.com/<proj>.json` sem auth → leitura/escrita do DB;
  `firebasestorage.googleapis.com` com regras abertas → listar arquivos.

## 5. Google Drive / Docs / Sheets

Links em JS/docs/e-mails (#2180521, #2926447):

```
https://docs.google.com/document/d/<id>/edit
https://drive.google.com/file/d/<id>/view
https://docs.google.com/spreadsheets/d/<id>
```

Se abrir sem login (ou com "qualquer pessoa com o link") e contiver PII/dados
internos → disclosure. Confirme o nível de acesso (`/edit` vs `/view`) e o
conteúdo.

## 6. Uploads com ID sequencial (sem listagem)

Mesmo sem listar o bucket, se a URL do arquivo usa ID incremental:

```
https://cdn.alvo.com/uploads/1001.jpg
https://cdn.alvo.com/uploads/1002.jpg
```

Baixe alguns vizinhos de uma conta de teste: se aparecerem arquivos de **outros**
usuários → disclosure (prove com 2–3 amostras, redija PII).

## Fuzzing desta superfície

```bash
# nomes de bucket a partir do alvo (empresa, produto, env)
for b in alvo alvo-prod alvo-staging alvo-dev alvo-backup alvo-uploads; do
  code=$(curl -s -o /dev/null -w '%{http_code}' "https://$b.s3.amazonaws.com/")
  echo "$code $b"
done
# caminhos de storage
ffuf -u "https://cdn.alvo.com/FUZZ" -w storage-paths.txt -mc 200 -fs 0
```

Wordlists: `bucket-names`, `s3-objects`, `firebase-paths`, `cloudinary-folders`
(ver skill de fuzzing).

## Evidência mínima (`record_finding`)

- `evidence`: URL do bucket/objeto + **resposta** (XML de listagem ou objeto
  lido), com PII redigida.
- `control_evidence`: um objeto inexistente retorna 404/403 (prova que o objeto
  real é acessível, não um proxy genérico).
- `confidence`: `high` se lê dado de outro usuário; `medium` se só listagem de
  arquivos públicos por design.

## Cobertura (`record_coverage`)

- `storage-descoberto` — bucket/container identificado?
- `listagem` — `ListBucketResult`/list acessível?
- `leitura` — objeto de outro usuário lido?
- `escrita` — upload/delete sem auth?
- `google-links` — Drive/Docs abertos?

## Falsos positivos e kill signals

- Bucket público só com **assets do site** (CSS/JS/imagens de marca) → não é
  achado (por design).
- Objeto exige assinatura (`X-Amz-Signature`) e retorna 403 sem ela → sem acesso.
- Link do Drive pede login / "solicitar acesso" → sem disclosure.
- Listagem desabilitada mas objeto inexistente também retorna 200 (proxy
  genérico) → confirme com `Content-Type`/conteúdo.
- Arquivo do **próprio** usuário de teste → não é vazamento.

## Orçamento e parada

- Descobrir o storage + uma prova de leitura de terceiro já fecha o achado.
- Não baixe o bucket inteiro; amostre 1–3 objetos e redija PII.
- Sem listagem e sem ID adivinhável, registre e siga para CI/CD (`disclosure-cicd-e-repositorios`).
