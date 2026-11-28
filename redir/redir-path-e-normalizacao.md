---
title: Open Redirect — Path traversal, normalização e bugs de concatenação
tags: [redir, open-redirect, path-traversal, normalizacao, str_replace, dotdot, double-slash, sitemap]
upstream: hexbrainai.com class=REDIR (HackerOne #3933198, #3599248, #169759, #387007, #840736, #320376)
---

# Open Redirect — path traversal, normalização e bugs de concatenação

> A classe mais sutil: o alvo monta o destino com `base + input` e conta com a
> normalização do servidor/navegador para "manter tudo no path". Sequências como
> `..`, `//`, `..;//` e prefixos removidos com a API errada **estendem o
> authority** e o destino escapa da origem.

## Quando usar

- O parâmetro é tratado como **caminho relativo** (`/conta`, `/home`), não URL.
- O código faz `base + path` ou remove um prefixo do `REQUEST_URI`.
- Existe um fix anterior de open redirect que você suspeita ser incompleto.

## 1. Traversal + scheme-relative (`/..//host`)

`/..//evil.test` normaliza para `//evil.test`, que o navegador resolve como
protocol-relative.

```
/auth/post-login?redirect=/..//google.com
```

Caso real (Lovable #3599248): o fix anterior só bloqueava `/\` e `/%5C`; o
`/..//` passou. Prova de fix incompleto — sempre tente variantes não cobertas.

## 2. `..;/` (path parameter do Tomcat/Spring)

O `;` faz o path parameter ser ignorado no roteamento, mas mantido na
normalização:

```
//blackfan.ru/..;/css
```

Caso real (idp.fr.cloud.gov #387007): `Location: //blackfan.ru/..;/css/`.

## 3. Prefixo removido com API errada (`str_replace` count)

O WordPress.org/openverse remove `/openverse` do path com
`str_replace('/openverse','',$path,$count)` acreditando que o 4º argumento é um
**limite**. Em PHP, o 4º argumento é um **out** (recebe a contagem) — logo
**todas** as ocorrências são removidas:

```
path:  /openverse/openverse@evil.example/
→      @evil.example/            (as duas removidas)
base:  https://openverse.wordpress.net   (sem barra final)
final: https://openverse.wordpress.net@evil.example/   (authority = evil.example)
```

Caso real (#3933198). Regra: procure `str_replace(...,1)` com 4º argumento
literal; é um padrão repetível de API mal usada. O fix é `str_starts_with` +
`substr`, ou `preg_replace('#^prefix#', '', $p, 1)`.

### Variante por sufixo de hostname

```
/openverse/openverse.evil.example/
→ https://openverse.wordpress.net.evil.example/
```

(só precisa de um registro DNS do atacante).

## 4. Barra final que decide path vs authority

Se a base **tem** barra final, `base + input` mantém o input no path. Se **não
tem**, o input pode estender o host:

```
base "https://alvo.com"   + "@evil.test"      → https://alvo.com@evil.test   (host=evil)
base "https://alvo.com/"  + "@evil.test"      → https://alvo.com/@evil.test  (path)
```

Por isso o `sanitize_callback` que remove a barra final do origin (#3933198) é
parte do bug. Ao testar, observe se a base tem barra.

## 5. `return_to` com `//` e traversal

```
/admin/bulk?return_to=/..//evil.com
```

Caso real (Shopify bulk #169759): `/..//evil.com` vira `//evil.com` após
normalização.

## 6. Backslash como separador

Navegadores tratam `\` como `/` em muitos contextos; parsers de servidor não.

```
ref_url=http://phishing.com\dashboard.myndr.net/../../
```

Caso real (Myndr #840736): o filtro procurava `dashboard.myndr.net` no começo
(após `http://`); o `\` encerra o host "legítimo" e o resto do path leva a
`phishing.com`. Teste `\`, `%5C`, `\\`.

## 7. Redirect encadeado por path (`index.php/...`)

Quando o app reescreve `index.php/<x>` para `<x>`, um segundo `index.php` no
path pode emendar host:

```
/index.php/index.php.evil.com   →  www.alvo.com.evil.com
```

Caso real (HackerOne #320376 e bypasses #439075/#562417). O fix que só bloqueia
a primeira ocorrência é incompleto — teste duplicar o prefixo.

## Checklist

- [ ] `/..//host`, `..;/`, `//host` (scheme-relative).
- [ ] `str_replace`/`substr` com 4º argumento errado (prefixo duplicado).
- [ ] base sem barra final + input que começa com `@`/`.host`.
- [ ] `return_to` com traversal.
- [ ] backslash (`\`, `%5C`).
- [ ] prefixo de rota duplicado (`index.php/index.php...`).
- [ ] fix anterior: quais variantes ele **não** cobre?

## Evidência mínima (`record_finding`)

- `evidence`: o `Location` final **exato** após a normalização do servidor.
- `control_evidence`: o mesmo endpoint com path benigno (`/home`) mostrando o
  `Location` interno normal.
- `impact`: declare que o destino externo é alcançado sem interação além do
  clique/login normal.

## Cobertura (`record_coverage`)

- `tipo` — traversal / prefixo / barra final / backslash / rota duplicada?
- `normalizacao` — o servidor normaliza antes ou depois de validar?
- `fix-anterior` — havia fix e ele foi contornado?
- `controle` — path benigno ficou interno?

## Falsos positivos e kill signals

- Servidor rejeita o path normalizado para externo (validação **após** a
  normalização, com allowlist) → sem bypass.
- `..` removido pelo WAF/proxy antes do app → payload não chega.
- Base **com** barra final e o app não concatena de forma insegura → sem efeito.
- `Location` final é same-origin após normalização do navegador.

## Orçamento e parada

- Comece pelo `..//` e pelo prefixo duplicado: cobrem a maioria dos bugs de
  concatenação.
- Um `Location` externo normalizado basta; não explore todas as variantes.
- Se a validação acontece após a normalização com allowlist, registre e siga.
