---
title: Information Disclosure — APIs, endpoints JSON e serialização
tags: [info, disclosure, api, json, rest, serialization, idor, enumeration, pii]
upstream: hexbrainai.com class=INFO (HackerOne #3000510, #542340, #196655, #221869, #2534458, #269230)
---

# Information Disclosure — APIs, endpoints JSON e serialização

> O bug mais comum da classe: um endpoint devolve **mais campos do que a tela
> mostra** — e-mail, telefone, tokens, hashes, flags internas. A tela é a
> interface; o JSON é a verdade. Sempre peça o `.json`/`Accept: application/json`.

## Quando usar

- Qualquer app com API REST/JSON, SPA, mobile backend.
- Você vê uma página (`/reports/123`, `/user/abc`) — tente a variante JSON.
- Há parâmetros de identificador (`id`, `uuid`, `email`, `username`).

## 1. Pedir a representação "rica"

Muitos apps têm uma view HTML (campos filtrados) e um serializer que devolve
**tudo** (#3000510: `/reports/:id.json` vazou e-mail, OTP backup codes,
`graphql_secret_token`).

```
GET /reports/123.json
GET /users/abc.json
GET /api/v1/items/123?format=json
GET /reports/123   +  Accept: application/json
GET /reports/123   +  X-Requested-With: XMLHttpRequest
```

Compare a resposta JSON com o que a tela mostra. Campo a mais = candidato.

## 2. Mass assignment / parâmetros extras no request

Envie campos que a UI não mostra e veja se voltam ampliados:

```json
{"include":"email,phone,token,internal_flags"}
{"fields":"*"}
{"expand":"all"}
{"detail":"full"}
```

Serializers tipo `to_json(include: ...)` / `@JsonView` / `fields`/`expand`
frequentemente aceitam o pedido do cliente sem checar permissão.

## 3. IDOR-por-identificador que vaza PII

Casos: `userUuid` no Uber (#542340), e-mail por `username`, telefone por e-mail
no reset (#2534458).

- Troque o identificador pelo de outro usuário (conta de teste A → B).
- Teste identificadores "públicos" (`username`, `email`) que retornam dados
  privados (telefone, e-mail, endereço).
- Em fluxos de convite/collaborator, o request pode conter o e-mail do outro
  usuário antes de ele aceitar (#269230).

> IDOR com PII é disclosure **e** acesso indevido; registre como disclosure se
> o núcleo é a exposição de dados (a skill de IDOR do pacote cobre o acesso).

## 4. Enumeração de e-mail/usuário

Endpoints que respondem diferente para existente vs. inexistente:

```
POST /api/password/reset   {"email":"a@b.com"}   → "enviado" vs "não encontrado"
GET  /api/users/lookup?email=a@b.com
GET  /jenkins/user/<name>/api/xml                 → <email> (caso Homebrew #221869)
GET  /api/username/available?u=admin
```

Teste também timing e códigos de status. Prove com **dois** valores (um válido
conhecido, um aleatório).

## 5. Serialização verbosa de modelos

`#509924` (GitLab): serializar um Project incluía **runner tokens**. Padrão:
endpoints que fazem `render json: obj` sem `as_json(only:)` vazam associações
inteiras. Procure respostas com objetos aninhados grandes (`user`, `owner`,
`settings`, `tokens`, `credentials`).

## 6. Diffs e "export"

- `Export as .zip`/CSV/PDF pode incluir anexos internos e atividade privada
  (#182358, #186230).
- Compare o export com o que a UI mostra: campos extras no CSV/ZIP são achado.

## 7. Cobertura de versões e formatos

Teste `v1`/`v2`, `?format=xml`, `/api/internal/`, GraphQL (`disclosure-graphql`).
APIs antigas costumam ter menos filtragem.

## Fuzzing desta superfície

```bash
# rotas e versões
ffuf -u "https://ALVO/FUZZ" -w api-endpoints.txt -mc 200,201,401,403 -fs 0
# parâmetros por endpoint (arjun) e variantes de formato
arjun -u "https://ALVO/api/v1/user" -m GET,POST
for f in json xml; do curl -s "https://ALVO/api/v1/user/1?format=$f"; done
```

Wordlists úteis: `api-endpoints`, `swagger.json`, `openapi.yaml` (ver skill de
fuzzing) e o próprio bundle JS (`disclosure-web-artefatos-e-sourcemaps`).

## Evidência mínima (`record_finding`)

- `evidence`: request + resposta JSON literal com o campo sensível (redija PII
  real de terceiros; use conta de teste).
- `control_evidence`: a mesma request para o **próprio** usuário (mostra que o
  campo existe) e/ou para um ID inexistente (404), provando que o dado é do
  outro usuário.
- `confidence`: `high` se o campo privado aparece; `medium` se é metadado.

## Cobertura (`record_coverage`)

- `representacao` — `.json`/Accept testados?
- `campos-extra` — serializer devolve mais que a UI?
- `idor` — identificador de outro usuário testado?
- `enumeracao` — existente vs inexistente diferenciado?
- `export` — ZIP/CSV inclui dados privados?

## Falsos positivos e kill signals

- Campo "sensível" que já é público (nome de usuário, avatar) → não é achado.
- E-mail do **próprio** usuário na resposta → normal.
- Resposta 401/403 consistente para todos os IDs → authz correta.
- "Enumeração" só por mensagem genérica idêntica → sem oracle.
- Dados de **conta de teste** que você mesmo criou → não é vazamento.

## Orçamento e parada

- Priorize endpoints que retornam objetos ricos (perfil, relatório, pedido).
- Prove com **uma** troca de ID (A→B) e um `.json`; não fuzz de IDs em massa.
- Se todos os campos privados forem filtrados, registre e vá para GraphQL.
