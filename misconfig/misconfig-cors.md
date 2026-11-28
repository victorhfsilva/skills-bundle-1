---
title: Misconfig — CORS mal configurado
tags: [misconfig, cors, origin, credentials, acao, null-origin, regex-bypass, same-origin]
upstream: hexbrainai.com (HackerOne #426165 Zomato, #235200 Semrush, #577969 LocalTapiola)
---

# Misconfig — CORS mal configurado

> CORS vira falha quando o servidor **reflete uma Origin arbitrária** e permite
> `credentials`. Aí qualquer site do atacante lê dados autenticados da vítima via
> `fetch`. Sem `credentials` e sem dado sensível, é ruído.

## Quando usar

- A API emite `Access-Control-Allow-Origin`/`Access-Control-Allow-Credentials`.
- Há endpoints que retornam PII/estado do usuário (perfil, faturas, tokens).
- Você vê `Access-Control-Allow-Origin: *` ou reflexão do `Origin` enviado.

## 1. Sondar a política

```bash
# sem Origin (baseline)
curl -sI https://ALVO/api/me | grep -i access-control

# com Origin de canário
curl -sI https://ALVO/api/me -H "Origin: https://canary-misconf-93471.example" \
  | grep -i 'access-control'
```

Compare. O achado nasce quando:

```
Access-Control-Allow-Origin: https://canary-misconf-93471.example   <- refletiu
Access-Control-Allow-Credentials: true                              <- credenciais
```

Zomato #426165: `Origin: developersxzomato.com` refletido em
`Access-Control-Allow-Origin` → leitura de dados sensíveis. Semrush #235200 e
LocalTapiola #577969: mesma classe.

## 2. Variações de bypass

| Teste | Por quê |
|---|---|
| `Origin: null` | iframes sandbox/`data:` geram `null` |
| `Origin: https://alvo.com.evil.com` | regex sem âncora (`$`) |
| `Origin: https://evil-alvo.com` | prefixo/sufixo mal ancorado |
| `Origin: https://alvo.com` (com `\` ou `.`) | normalização de URL |
| `Origin: http://alvo.com` | esquema não checado |
| dois `Origin` headers | parser usa o primeiro/último |
| `Origin: https://sub.alvo.com` | subdomínio tomado (ver takeover) |

Só vale se a resposta **reflete a Origin de canário** (não a fixa) e permite
credenciais.

## 3. Provar a leitura em navegador

A prova forte é uma página que faz `fetch` com `credentials: 'include'` e exibe o
dado da vítima:

```html
<script>
fetch('https://ALVO/api/me', {credentials:'include'})
  .then(r => r.text())
  .then(t => { document.title = 'OK'; console.log(t); });
</script>
```

Hospede em `https://canary-misconf-93471.example` e, logado como vítima, abra.
Se o console mostra o JSON de `/api/me`, é exploração real.

> Limite do agente: sem navegador, prove por headers + a existência do endpoint
> autenticado. A leitura cross-origin efetiva é verificação do operador.

## 4. O que eleva a severidade

- `Access-Control-Allow-Credentials: true` + endpoint com PII → High.
- Endpoint com **token de sessão/API key** no corpo → Critical (ATO).
- Apenas `*` em conteúdo público → não é falha.
- Bypass de IP allowlist via proxy do navegador (sem credentials) → Medium.

## Evidência mínima (`record_finding`)

- `endpoint` + `Origin` de canário enviado.
- `evidence`: headers literais (`Access-Control-Allow-Origin: <canário>`,
  `Allow-Credentials: true`) + o corpo do endpoint com dado sensível.
- `control_evidence`: a mesma requisição sem `Origin` (baseline) e com uma Origin
  **não** permitida (deve não refletir).
- `impact`: qual dado autenticado é legível.

## Cobertura (`record_coverage`)

- `reflect` — Origin refletida?
- `credentials` — `Allow-Credentials: true`?
- `dado` — o endpoint retorna PII/token?
- `bypass` — null/regex/subdomínio necessário?
- `navegador` — leitura cross-origin confirmada?

## Falsos positivos e kill signals

- `Access-Control-Allow-Origin: *` **sem** credentials em dado público → sem
  impacto.
- Origin refletida mas `Allow-Credentials` ausente **e** endpoint exige cookie →
  não lê.
- `Vary: Origin` presente e allowlist real (não reflete canário).
- Endpoint retorna só conteúdo público.
- Reflexão só no preflight `OPTIONS`, mas o `GET` real não permite.

## Orçamento e parada

- Baseline + canário decidem em 2 requisições; não teste 20 Origins.
- Sem reflexão do canário, pare; sem credentials, só escale se houver token no
  corpo.
- A prova em navegador é do operador; registre a limitação se não executar.
