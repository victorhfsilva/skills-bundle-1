---
title: RCE — Triagem, impacto e disciplina de PoC
tags: [rce, triagem, severidade, impacto, poc, evidencia, contexto, cadeia, cvss]
upstream: hexbrainai.com (classe RCE, 831 relatórios), core-triage-validation.md, core-evidence-hygiene.md
---

# RCE — triagem, impacto e disciplina de PoC

> RCE é a classe de maior pagamento e a que mais sofre com **PoC exagerada**:
> reverse shell desnecessária, dano a terceiros, evidência sem contexto. Esta
> skill decide se o achado é real, qual o impacto e como provar com o **mínimo**
> de pegada.

## Quando usar

- Antes de escrever o relatório de qualquer RCE.
- Quando você tem um "quase RCE" (erro de shell, atraso, callback ambíguo) e
  precisa decidir se vale reportar.
- Para classificar severidade e montar a cadeia de impacto.

## 1. Gate de confirmação (7 perguntas)

Responda **todas** antes de chamar de RCE:

1. O input chega a um sink de execução (shell/template/deserializer/processador)?
2. Eu vi **saída de comando** (`id`/`whoami`) ou **callback** ao meu listener?
3. A execução é no **alvo**, não no meu ambiente de teste?
4. O comando foi **meu** (não um eco do input)?
5. O efeito é **reproduzível** (2ª tentativa também executa)?
6. Sei o **contexto** (usuário/host/container)?
7. A prova não depende de dano a terceiros?

Qualquer "não" → não é RCE confirmado. Registre o que é (ex.: "command injection
não confirmada", "JNDI callback").

## 2. Severidade por contexto

| Situação | CVSS aprox. | Severidade |
|---|---|---|
| RCE não autenticado, root/SYSTEM | 9.8–10 | Critical |
| RCE autenticado (usuário comum), app server | 8.8 | Critical/High |
| RCE que exige admin/painel já comprometido | 7.2 | High |
| JNDI/Log4Shell só callback (sem execução) | 7.5–8.1 | High |
| RCE em container isolado sem segredos | 7.5 | High |
| Command injection com efeito só de leitura de arquivo | 6.5 | Medium |
| Erro de shell sem execução provada | — | não reportar como RCE |

Contexto eleva: `root`, acesso a **credenciais de cloud** (`~/.aws`, env), host
fora do container, movimento lateral. Ver `core-triage-validation.md`.

## 3. Disciplina de PoC (mínimo necessário)

- **`id`/`whoami`** provam execução; reverse shell **não** é necessária.
- **Não** faça: apagar arquivos, exfiltrar dados reais, instalar persistência,
  varrer a rede interna, criptografar nada.
- Um comando, um arquivo controlado, um callback. Nada além.
- Reverta o que criou (webshell, arquivo, job) quando possível.
- Em upload/webshell, **remova** o arquivo ao final e registre o cleanup.

## 4. Evidência com higiene

- Redija segredos: `env`, tokens, chaves — mostre só o suficiente (ver
  `core-evidence-hygiene.md`).
- Capture: requisição (payload) + resposta (saída) + contexto (`id`).
- Para OOB: linha do listener com **timestamp** e caminho único.
- Para blind/time-based: baseline + injetado, com a diferença de tempo.
- Não cole dumps de `/etc/passwd` inteiros; um trecho basta.

## 5. RCE em cadeia (como pontuar)

RCE costuma ser o **elo final**. No relatório, mostre a cadeia inteira:

```
SQLi (leitura) → xp_cmdshell → RCE
upload de imagem → ExifTool → RCE
SSRF → Jenkins interno → RCE
leitura de arquivo → credencial → painel → command injection
```

Cada elo com sua requisição; o impacto é o elo final (execução). Ver
`rce-sqli-traversal-e-ssrf-to-rce` e `rce-supply-chain-e-cicd`.

## 6. Quando NÃO é RCE

| Sinal | O que é |
|---|---|
| Erro `sh:`/`500` sem saída nem callback | injeção não confirmada |
| Atraso de `sleep` sem repetir | possível timeout, não provado |
| Callback DNS sem HTTP | prefetch/resolver, não execução |
| Payload refletido | XSS/HTML injection |
| Upload sem URL executável | stored XSS/info leak |
| Desserialização sem gadget | object injection (talvez DoS) |
| LFI sem caminho de execução | leitura de arquivo |
| SSRF sem serviço com exec | SSRF |

## 7. Título e impacto (fórmula)

```
RCE [não autenticado] em <endpoint> via <vetor> permite <impacto>
```

Exemplos:

- "RCE não autenticado em `/api/ping` via injeção de comando permite execução
  como `www-data` no host de produção"
- "RCE via ExifTool em upload de snippet permite execução como `git` no GitLab
  Workhorse"
- "JNDI injection (Log4Shell) em header `User-Agent` permite RCE no servidor Java"

Impacto: descreva **o que o processo alcança** (dados, credenciais, rede), não
"poderia comprometer o servidor".

## Evidência mínima (`record_finding`)

- `gate`: as 7 perguntas respondidas (verde/vermelho).
- `evidence`: saída de `id`/callback + contexto.
- `severity` + `cvss` justificado pelo contexto.
- `chain` (se houver) com cada elo.
- `cleanup`: o que foi revertido/removido.

## Cobertura (`record_coverage`)

- `confirmacao` — saída/callback reproduzível?
- `contexto` — usuário/host/container?
- `cadeia` — elos documentados?
- `higiene` — segredos redigidos?
- `cleanup` — artefatos removidos?

## Falsos positivos e kill signals

- Reverse shell que "não veio" mas o `id` veio → é RCE; registre o `id`, não o
  shell.
- Callback de **scanner** (não do alvo) → confira o caminho único e o horário.
- Saída de comando idêntica ao seu teste local → você executou na sua máquina.
- "RCE" que na verdade é DoS (crash do serviço) → classe diferente.
- Cadeia com elo quebrado (SQLi não executa) → reporte o primitivo, não RCE.

## Orçamento e parada

- Gate de 7 perguntas antes de escrever: economiza N/A.
- PoC mínima (`id`) encerra a caçada; não "melhore" o exploit.
- Se o gate falha, registre o achado no nível correto e siga; não force RCE.
