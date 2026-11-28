---
title: IDOR não autenticado e acesso a arquivos/anexos
tags: [idor, unauthenticated, arquivo, anexo, active-storage, download, signed-url, reference, bugs-json]
upstream: hexbrainai.com (HackerOne #1626508 DoD, #3869124 Weblate, #3467641 Basecamp, #3862641 HackerOne, #2487889 HackerOne, #2442008 HackerOne, #1034346 HackerOne)
---

# IDOR não autenticado e acesso a arquivos/anexos

> O IDOR mais grave é o que **dispensa login**. Quando o objeto é um arquivo,
> anexo, PDF, fatura ou export, o "ID na URL" pode expor PII e documentos
> internos para qualquer um. A ausência de sessão não é pré-requisito: se o
> endpoint responde sem cookie, é um achado ainda mais forte.

## Quando usar

- Endpoints de download/preview: `/Download.aspx?id=`, `/files/{id}`,
  `/attachments/{id}`, `/exports/{id}`, `/preview/{token}`.
- URLs de storage: Active Storage do Rails (`/rails/active_storage/...`),
  S3/GCS assinado, `reference.json`, `bugs.json`.
- Qualquer recurso cujo link você copia da UI e abre em outra aba.

## 1. Teste sem sessão primeiro

Antes de trocar IDs, abra o link do **seu** arquivo em uma janela anônima (sem
cookie). Se ele abre, você já tem um possível IDOR não autenticado.

```bash
curl -s "https://ALVO/Download.aspx?id=4675" -o out.bin -D -
```

Caso real (DoD #1626508): `Download.aspx?id=4675` com IDs variáveis expunha
contratos e documentos com **PII de usuários e militares** a um atacante **não
autenticado**.

## 2. Trocar o ID no arquivo/referência

- Weblate #3869124: `/{lang}/payment/{uuid}/edit/` acessível **sem login** —
  qualquer um editava dados de cobrança só com o UUID do pagamento.
- HackerOne #3862641: `/reports/{id}/reference.json` expunha detalhes de
  relatório de outro usuário.
- HackerOne #2487889: `POST /bugs.json` com `organization_id` de outra org
  retornava títulos/URLs/estado/severidade de relatórios alheios.
- HackerOne #2442008 / #1034346: anexos de relatórios/descarte acessíveis por ID
  → vazamento de anexos e rascunhos de outros usuários.

## 3. Active Storage / URLs "não adivinháveis"

Basecamp #3467641: URLs do Active Storage (preview/download) eram acessíveis
**sem autenticação**, mesmo que o usuário não fosse dono do recurso. O link não
precisa ser adivinhado — ele é **entregue na UI** e reaproveitado em outra sessão.

Teste:

1. Como A, suba um arquivo e copie a URL de preview/download.
2. Abra a URL em sessão anônima e como B.
3. Se o conteúdo aparece, é IDOR de arquivo (falta de escopo de permissão).

## 4. URLs assinadas / tokens de curta duração

- Se a URL tem `token`/`signature`/`X-Amz-Signature`, verifique se a assinatura é
  realmente validada e se **expira**. Uma URL "assinada" que aceita trocar o
  path/ID sem invalidar a assinatura é IDOR.
- Teste remover o token, trocar o ID mantendo o token, e reutilizar após expirar.

## 5. Enumeração de IDs de arquivo

IDs de anexo costumam ser numéricos e sequenciais. Prove com um intervalo curto
(ver `idor-identificadores-e-enumeracao`) e **pare** — não baixe a base inteira.

## 6. Prova com dado único

Para arquivos, o dado único pode ser: nome do titular, número de contrato, PII no
PDF, caminho interno, metadados. Extraia **apenas** o mínimo necessário para
provar (ver `core-evidence-hygiene`) e redija o resto.

## Evidência mínima (`record_finding`)

- `endpoint` exato + `id` usado + se foi **sem autenticação** ou com sessão de A.
- `evidence`: headers da resposta (200, `Content-Type`, `Content-Disposition`) +
  trecho mínimo do conteúdo que comprova o dado de B (redigido).
- `control_evidence`: a mesma URL com o seu próprio ID (mostra seu arquivo) e a
  resposta 401/403 quando você tenta um ID inexistente (mostra que o ID é o eixo).
- `auth_state`: `unauthenticated` / `authenticated-as-A`.

## Cobertura (`record_coverage`)

- `sem-sessao` — o link abre anonimamente?
- `troca-de-id` — outro ID retorna arquivo de B?
- `storage-url` — Active Storage/S3/GCS sem escopo?
- `token` — URL assinada valida ID/expiração?
- `enumeracao` — IDs sequenciais de anexo?

## Falsos positivos e kill signals

- Arquivo é **público por design** (asset estático, imagem de marketing, doc
  aberto) → não é IDOR.
- URL assinada que expira e valida o path corretamente → seguro.
- 401/403/redirect para login ao abrir sem sessão → há autenticação.
- Conteúdo retornado é uma **página de erro** ou placeholder, não o arquivo de B.
- Link de compartilhamento intencional (share link) — não é IDOR.

## Orçamento e parada

- Teste sem sessão primeiro: é a prova mais forte e mais barata.
- Um arquivo controlado de B basta; não baixe múltiplos de terceiros.
- Redija PII real na evidência; guarde só o trecho que comprova o acesso.
