---
title: SQLi — Headers, cookies e pontos não-óbvios
tags: [sqli, header, user-agent, referer, cookie, x-forwarded-for, path, json, campo]
upstream: hexbrainai.com (HackerOne #297478 GSA User-Agent, #2599826 DoD UA, #995122 DoD Referer, #761304 MTN cookie, #2633959/#2958619 MTN path, #383127 Valve array)
---

# SQLi — headers, cookies e pontos não-óbvios

> Muitos SQLi não estão na query string: estão em `User-Agent`, `Referer`,
> `X-Forwarded-For`, cookie, **path segment**, campo de array (`x[]`) e GraphQL.
> Scanners olham URL; você olha tudo que vira query.

## Quando usar

- A query string parece limpa mas há logging/analytics/filtros que usam headers.
- Parâmetros em path, cookie, array, JSON, GraphQL.
- Você quer achar o SQLi que o scanner perdeu.

## 1. User-Agent (muito comum em logs)

GSA #297478: `User-Agent: ...'XOR(if(now()=sysdate(),sleep(5*5),0))OR'` → 25s.
DoD #2599826: `User-Agent: ...' AND 8074=8074-- ` boolean.

```http
GET /dashboard HTTP/1.1
User-Agent: Mozilla/5.0' AND SLEEP(5)-- -
```

O app grava o UA em tabela de log/analytics com SQL não parametrizado.

## 2. Referer

DoD #995122: `Referer: ...q='+(select*from(select(sleep(7*7)))a)+'` → atraso
proporcional. Teste o `Referer` com `sleep`.

## 3. Cookie

MTN #761304: cookie `lang` com `'` quebrava a query; `''` normalizava → SQLi.
Teste cada cookie com `'`/`''` e `SLEEP`.

```http
Cookie: lang=en' AND SLEEP(5)-- -
```

## 4. Path segment

- MTN #2633959: `/customerId/732562'/contactPersonId/0` quebrou a query.
- MTN #2958619: `.../device-cover/')`.

Teste aspas em **cada** segmento numérico/string do path.

## 5. Arrays e JSON

Valve #383127: `countryFilter[]` no `report_xml.php` → injeção via array PHP.

```http
GET /report_xml.php?countryFilter[]=1' AND SLEEP(5)-- -
```

Teste `param[]`, `param[key]`, JSON `{"field":"..."}` com aspas.

## 6. GraphQL

HackerOne #435066: `embedded_submission_form_uuid` no `/graphql` → injeção
(PG::SyntaxError). Ver `sqli-graphql-e-nosql`.

## 7. Confirmar

| Ponto | Payload |
|---|---|
| UA/Referer | `' AND SLEEP(5)-- -` |
| cookie | `'`/`''` + `SLEEP` |
| path | `'/` por segmento |
| array | `x[]=1'` |

## Evidência mínima (`record_finding`)

- `ponto` exato (header/cookie/path/array) + payload.
- `evidence`: erro/atraso/dado atribuível **àquele** ponto (baseline vs injetado).
- `control_evidence`: o mesmo request com o header benigno (sem atraso/erro).
- `impact`: o que a injeção alcança.

## Cobertura (`record_coverage`)

- `headers` — UA/Referer/XFF?
- `cookie` — quais?
- `path` — segmentos?
- `array/json` — `[]`/JSON?
- `graphql` — arg?

## Falsos positivos e kill signals

- Header refletido na página (XSS) sem tocar o banco.
- Atraso de logging assíncrono (não escala com sleep).
- WAF sanitiza header (ver `sqli-waf-e-bypass`).
- Cookie assinado/criptografado (não vira query).
- Path normalizado antes da query.

## Orçamento e parada

- Teste UA/Referer/cookie com `sleep` (barato) em endpoints que logam.
- Path: uma aspa por segmento, pare no que quebrar.
- Confirme atribuição (baseline) antes de reportar.
