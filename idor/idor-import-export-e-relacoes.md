---
title: IDOR em import/export e reatribuição de relações
tags: [idor, import, export, tarball, relacao, issue-ids, upload, migration, graphql, gitlab, github]
upstream: hexbrainai.com (HackerOne #743953 GitLab, #767770 GitLab, #534794 GitLab, #3506183 GitHub, #2528293 GitLab)
---

# IDOR em import/export e reatribuição de relações

> A forma mais sutil de IDOR não troca um ID na URL: ela **injeta IDs de outros
> usuários dentro de um arquivo de import** (tarball, JSON, projeto). O servidor
> restaura o conteúdo e, ao "religar" objetos por ID, anexa recursos alheios ao
> seu projeto.

## Quando usar

- O produto tem **import/export** de projeto, workspace, backup, arquivo `.tar`,
  `.json`, `.zip`, migration.
- Você vê campos como `issue_ids`, `merge_request_ids`, `board_ids`, `note_ids`,
  `upload_ids`, `migration_id` em um arquivo de export.
- Endpoints de **restore/import/migration upload** que aceitam um identificador.

## 1. O primitivo: IDs incrementais em arquivo de export

GitLab #743953 / #767770: um export de projeto contém, no `project.json`, listas
como:

```json
{
  "attributes": {
    "issue_ids": [27422144],
    "description": "Set from attributes[description]"
  }
}
```

Ao importar o tarball, o `project_tree_restorer.rb` faz
`project.assign_attributes(project_params)` e **relaciona** issues/merge
requests/boards pelo `id` numérico. Como o ID é incremental, o atacante "rouba"
issues/MRs de outros projetos inserindo IDs alheios.

Passos:

1. Faça um export do **seu** projeto e descompacte.
2. Edite o `project.json` com `issue_ids`/`merge_request_ids` de outros projetos.
3. Reempacote e importe como outro projeto.
4. Veja se os issues/MRs de outros usuários aparecem no seu projeto.

## 2. Sobrescrita de upload por import

GitLab #534794: importar um projeto modificado permitia **sobrescrever os
arquivos de upload servidos de outros usuários**. O export referencia o upload
por caminho/segredo (`./uploads/<hash>/arquivo.jpg`); ao importar, o novo projeto
passa a servir o mesmo caminho com **seu** conteúdo — podendo backdoorar binários
compilados e espalhar malware.

Teste:

- exporte seu projeto com um upload;
- altere o `secret`/caminho do upload no export para o de outro projeto;
- importe e verifique se o arquivo servido no projeto alvo mudou.

## 3. Migration upload (GitHub)

GitHub #3506183: o endpoint de **repository migration upload** não checava
autorização. Fornecendo o **migration identifier** de outra pessoa, o atacante
sobrescrevia/replaceava o arquivo de migration da vítima → a vítima baixaria
dados controlados pelo atacante no restore.

Padrão: qualquer "upload" que aceite um `migration_id`/`export_id`/`job_id` sem
checar dono é IDOR de escrita sobre o artefato de outro.

## 4. Restore/religação de objetos relacionados

Sempre que o import "reconecta" entidades por ID, teste a injeção de IDs de
terceiros:

- issues, merge requests, boards, notes, uploads, pipelines, releases;
- no GraphQL: `migrationId`, `projectId`, `targetProjectId` no input.

O impacto é: você **anexa** recursos de outro dono ao seu projeto (leitura) ou
**sobrescreve** recursos de outro (escrita).

## 5. Export como fonte de IDs

O próprio export é uma mina de IDs: ele revela `issue_ids`, `upload secrets`,
`project_id` internos. Use-o para obter os IDs da vítima antes de injetá-los
(ver `idor-identificadores-e-enumeracao`).

## Evidência mínima (`record_finding`)

- `artifact`: o tarball/JSON modificado (ou o diff do campo injetado).
- `evidence`: o objeto de B (issue/MR/upload) aparecendo no **seu** projeto após
  o import, ou o arquivo de B alterado.
- `control_evidence`: import com IDs **seus** (comportamento normal) e o mesmo
  import sem a modificação.
- `reproduction`: passos de export → edição → repack → import.

## Cobertura (`record_coverage`)

- `injecao-ids` — IDs de outro projeto aceitos no import?
- `relacoes` — issues/MRs/boards/notes religados a outro dono?
- `upload-overwrite` — arquivo de B sobrescrito?
- `migration-id` — endpoint de migration valida dono?
- `export-recon` — o export revelou IDs internos?

## Falsos positivos e kill signals

- O import valida que os IDs pertencem ao **mesmo** projeto/namespace → seguro.
- O objeto "anexado" é uma **cópia** (snapshot) e não o original de B.
- Import falha com erro de autorização ao injetar ID alheio.
- Upload sobrescrito é só o **seu** próprio arquivo.
- IDs injetados são ignorados (o restorer recria do zero com novos IDs).

## Orçamento e parada

- Use dois projetos controlados (A atacante, B vítima) — nunca projetos reais de
  terceiros.
- Prova mínima: um issue/MR de B aparece no seu projeto, ou um upload de B muda.
- Não execute import em produção de terceiros; documente o passo a passo.
