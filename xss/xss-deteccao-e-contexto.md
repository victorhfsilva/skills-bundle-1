---
title: XSS — Detecção, canário e mapa de contexto
tags: [xss, deteccao, contexto, reflexao, canario, stored, dom, triagem]
upstream: xss-skills-material/main.txt, xss-skills-material/XSS.md
---

# XSS — detecção, canário e mapa de contexto

> Regra de ouro: **XSS é provado por reflexão não escapada no contexto certo**, não
> por "o parâmetro aparece na resposta". Antes de qualquer payload de execução,
> determine *onde* e *como* o input é inserido.

## Quando usar

- Primeiro passo de qualquer caçada de XSS (`--focus xss`).
- Sempre que um parâmetro, header, campo de formulário ou corpo JSON reaparece
  na resposta.
- Antes de escolher a técnica: contexto e encoding decidem qual skill usar
  (`xss-bypass-encoding-js`, `xss-atributos-e-urls`, `xss-bypass-tags-e-filtros`).

## 1. Canário único por entrada

Use um identificador que não exista na página (evita confundir com exemplos do
próprio site):

```
canary = xss<6 dígitos aleatórios>        ex.: xss93471
probe  = alert(93471)                     (o número é a prova)
```

Injete o canário em **cada** entrada, uma por vez, e guarde qual entrada gerou
qual canário. Nunca reuse o mesmo valor em dois campos: você perde a atribuição.

Entradas que costumam refletir:

- query string, path segment, fragmento (quando enviado ao servidor);
- campos de formulário (GET/POST), corpo JSON, multipart;
- headers: `User-Agent`, `Referer`, `X-Forwarded-Host`, `Origin`, `Accept-Language`;
- mensagens de erro, página 404, busca, "nenhum resultado para X";
- respostas de API consumidas por JS (o reflexo pode estar no JSON e ser
  renderizado no navegador depois);
- metadados: nome de arquivo no upload, nome de projeto, título de ticket.

## 2. Procurar o canário no corpo

Salve a resposta e busque o canário **junto com a tag**:

```bash
# reflexão crua (HTML injetado)
grep -n "xss93471" resp.html
grep -n "<h1>xss93471</h1>" resp.html        # HTML injection confirmada
grep -n "&lt;h1&gt;xss93471" resp.html       # escapado = não é injeção

# descobrir quais tags sobrevivem (em massa)
grep -o ">xss93471</[a-z0-9]*" resp.html
```

Classifique o resultado:

| O que aparece | Conclusão |
|---|---|
| `<h1>xss93471</h1>` | HTML injection confirmada → siga para execução |
| `&lt;h1&gt;xss93471&lt;/h1&gt;` | HTML-encoded → tente contexto de atributo/JS |
| `value="xss93471"` | contexto de atributo → `xss-atributos-e-urls` |
| `var q = 'xss93471'` | string JS → `xss-bypass-encoding-js` |
| nada | sem reflexão nessa resposta; teste outros endpoints |

## 3. Mapa de encoding (o que decide a técnica)

Envie os caracteres de teste e observe **cada um** na resposta:

```
'"`<>/\&
```

Monte a matriz: quais são *encoded* (`&lt;`, `&quot;`, `&#39;`), quais são
*escapados com barra* (`\'`), quais são *removidos* e quais passam **crus**.

| Cru | Consequência |
|---|---|
| `<` e `>` | tags diretas: `<script>`, `<img onerror>`, `</script>` break |
| `"` | fecha atributo com aspas duplas |
| `'` | fecha string/atributo com aspas simples |
| `` ` `` | template literal (`${...}`) |
| `\` | quebra escaping de `'`/`"` (ver skill de encoding) |

Sem esse mapa você vai testar payloads aleatórios e concluir "não tem XSS" por
engano.

## 4. Refletido × armazenado × DOM × blind

- **Refletido**: o canário volta na mesma resposta.
- **Armazenado**: injete, depois **releia outras páginas e endpoints** que
  exibem o dado (perfil, listagem, painel, export, e-mail de notificação). Um
  stored XSS pode aparecer em uma resposta diferente da que você testou.
- **DOM**: o valor não volta no HTML do servidor, mas é lido por JS
  (`location.hash`, `innerHTML`, `document.write`). Sem navegador, isso vira
  **hipótese**: registre o sink e a fonte, não como achado confirmado.
- **Blind**: nada visível para você; use OOB (`xss-blind-oob`).

## 5. Confirmar antes de escalar

Ordem barata → cara:

1. **HTML injection**: `<h1>canary</h1>` cru no corpo.
2. **Contexto**: determine o mapa de encoding.
3. **Execução**: só então aplique o payload da skill correspondente.

Se (1) falha, não insista em payloads de execução no mesmo contexto — mude de
contexto (atributo, JS, URL) ou de entrada.

## Evidência mínima (`record_finding`)

- `endpoint` + `method` exatos, com o payload na URL/corpo.
- `evidence`: trecho **literal** da resposta com o canário e a tag crua,
  mostrando que não há encoding.
- `control_evidence`: a mesma requisição com entrada benigna (ex.: `xss93471`
  sem tag) para provar que a diferença vem da injeção, não do template.
- `confidence`: `high` apenas com reflexão crua no contexto correto; `medium`
  se o contexto depende de JS que você não executou.

## Cobertura (`record_coverage`)

Registre cada teste da matriz com resultado explícito:

- `reflexao-html` — canário com tag aparece cru?
- `mapa-de-encoding` — quais caracteres passam?
- `contexto` — texto / atributo / URL / JS / DOM?
- `armazenado` — reaparece em outra página?
- `headers` — algum header reflete?

## Falsos positivos e kill signals

- Canário aparece **só** dentro de JSON com `Content-Type: application/json`
  e o cliente não injeta em HTML → não é XSS (no máximo JSON hijacking, outro bug).
- Reflexo dentro de `<textarea>`/`<title>` sem forma de fechar a tag.
- Entidade corretamente codificada (`&lt;`, `&quot;`, `&#x27;`) em **todos** os
  contextos → sem injeção.
- Payload aparece em um comentário HTML `<!-- -->` que o navegador não executa.
- Página que só renderiza o valor via `textContent` (DOM sink seguro).

## Limitação do agente (importante)

O agente **não tem navegador**: ele prova reflexão e contexto por HTTP, não
execução de JavaScript. Portanto:

- Achado confirmado = reflexão crua + payload correto para o contexto.
- Execução no navegador é **verificação do operador** (ou `limitação` no
  relatório), salvo se houver browser disponível na execução.
- Nunca escreva "executou" se você só viu o payload no corpo da resposta.

## Orçamento e parada

- Mapeie contexto antes de gastar requisições com payloads.
- 2 ciclos sem reflexão nova → consolide o que tem e passe para outra entrada.
- Registre os testes cobertos mesmo quando negativos: cobertura negativa também
  é resultado.
