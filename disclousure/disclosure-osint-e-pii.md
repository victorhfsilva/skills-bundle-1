---
title: Information Disclosure — OSINT, PII e dados de terceiros
tags: [info, disclosure, osint, pii, email-enumeration, breach, google-dorks, github, impersonation]
upstream: hexbrainai.com class=INFO (HackerOne #221869, #3250691, #2926447, #1285115, #1234406, #2534458, #202823)
---

# Information Disclosure — OSINT, PII e dados de terceiros

> Parte da classe vem de **fora do app**: dados indexados (Google dorks), PII em
> links públicos, credenciais em bases de vazamento, e metadados que permitem
> **enumerar** usuários. A prova é o dado em si, com escopo e redação corretos.

## Quando usar

- O alvo publica documentos/planilhas/relatórios e há chance de indexação.
- Existe funcionalidade de "esqueci a senha"/cadastro (enumeração).
- Você quer confirmar vazamento de credenciais antes de reportar.

## 1. Google dorks no domínio

```
site:alvo.com (ext:pdf OR ext:xls OR ext:docx OR ext:csv)
site:alvo.com inurl:admin OR inurl:internal OR inurl:dashboard
site:alvo.com "confidential" OR "internal use only"
site:docs.google.com "alvo.com"
site:drive.google.com "alvo.com"
site:pastebin.com "alvo.com"
```

Caso #2926447: link de Google Drive público com ordens militares/PII. Caso
#1285115: e-mails/meeting info em programa privado.

## 2. Enumeração de e-mail/usuário

- Reset/cadastro/login com mensagens ou códigos diferentes (#221869 Jenkins
  `/user/<u>/api/xml` expõe e-mail).
- APIs de "check username/email" (`/api/username/available`).
- Fluxo de convite que confirma existência.

Prove com **dois** valores: um conhecido válido e um aleatório. Documente o
oracle (status/mensagem/tempo).

## 3. Credenciais vazadas (breach)

Caso #3250691: credenciais em base de vazamento (leakradar), incluindo conta de
funcionário.

- Use fontes legítimas (HIBP, breach corporativo autorizado) — **não** baixe
  dumps ilegais.
- Prove que a credencial **funciona** (login na conta de teste/escopo) antes de
  reportar; credencial antiga não é achado.
- Nunca poste a senha; redija e descreva o tipo.

## 4. PII em endpoints e respostas

- Localização exata (#1234406): um endpoint devolvia lat/long de outro usuário.
- Telefone por e-mail (#2534458), e-mail por username (#202823).
- Documentos de uploads acessíveis (ver `disclosure-cloud-e-storage`).

Regra: PII de **outro** usuário (não da sua conta de teste) é o achado. Prove
com a menor amostra possível e redija.

## 5. Metadados e fingerprint OSINT

- Autores/versões em PDFs (`exiftool doc.pdf`) — nomes internos, software.
- `robots.txt`/`sitemap.xml` com paths internos (ver skill de fuzzing).
- Cabeçalhos de e-mail (`Received`) revelando infra interna.

## 6. Impersonation / dangling social links

Caso Liberapay-like: perfil "verificado" aponta para conta social **expirada**
que pode ser tomada → impersonation. Verifique links sociais do alvo que
apontam para handles livres (registráveis) e confirme o sequestro do link.

## Fuzzing/coleta desta superfície

```bash
# dorks (via search engine manual ou API autorizada)
# enumeração de usuário em endpoint de lookup
for u in admin test user1 zzz-nao-existe-93471; do
  curl -s -o /dev/null -w "$u %{http_code} %{size_download}\n" "https://ALVO/api/lookup?u=$u"
done
# metadados de documentos
exiftool -a -G1 doc.pdf | grep -iE "author|creator|company|email"
```

Wordlists: `usernames`, `emails`, `dorks` (ver skill de fuzzing).

## Evidência mínima (`record_finding`)

- `evidence`: o dado em si (documento, resposta de API, captura de enumeração),
  com PII **redigida** e o mínimo necessário.
- `control_evidence`: valor aleatório/inexistente mostrando o comportamento
  "normal" (para enumeração) ou a página sem o dado.
- `confidence`: `high` com PII de terceiro verificável; `medium` se é
  metadado/fingerprint.

## Cobertura (`record_coverage`)

- `dorks` — busca por documentos/PII feita?
- `enumeracao` — existente vs inexistente testado?
- `breach` — credencial verificada (sem baixar dumps ilegais)?
- `pii-endpoint` — dado de outro usuário?
- `social-links` — links expirados/tomáveis?

## Falsos positivos e kill signals

- PII do **próprio** usuário de teste → não é vazamento.
- Credencial vazada mas **inválida/expirada** → não é achado.
- Documento público **intencional** sem dado sensível → não é achado.
- Enumeração com resposta **idêntica** para válido/inválido → sem oracle.
- Metadado genérico (autor = "Microsoft Word") → informativo.
- Dump de breach obtido por meio ilegal → **não** use; reporte só via fonte
  legítima.

## Orçamento e parada

- Dorks + enumeração de e-mail são baratos; faça antes de explorar.
- Prove **uma** instância de PII de terceiro com redação; não colete em massa.
- Se nada sensível aparecer, registre a cobertura negativa e encerre a classe.
