---
title: SQLi — Segunda ordem, ORM e parâmetros internos
tags: [sqli, segunda-ordem, orm, django, filteredrelation, q-objects, connector, jsonfield, columntype, like]
upstream: hexbrainai.com (HackerOne #3292573 Django FilteredRelation, #3335709 Django Q _connector, #3462991 Nextcloud column type, #2588426 Django JSONField, #2646493 Django values, #852306 LIKE wildcard)
---

# SQLi — segunda ordem, ORM e parâmetros internos

> Nem toda SQLi vem de `?id=`. Ela aparece **depois** que um valor é salvo e
> reusado (segunda ordem), em **parâmetros internos do ORM** (`_connector`,
> `column type`, JSON key), e em **`LIKE`/`ORDER BY`** que não são parametrizáveis.

## Quando usar

- Você salva um valor (perfil, campo, nome de coluna) e ele reaparece numa query.
- Stack usa ORM (Django/SQLAlchemy/ActiveRecord) e aceita nomes de campo/relação.
- Filtros `LIKE`, `ORDER BY`, `GROUP BY` com input do usuário.

## 1. Segunda ordem (stored)

1. Salve o payload num campo (`name = "x' OR 1=1-- -"`).
2. Faça o app **usar** esse valor numa query (relatório, export, busca, filtro).
3. Veja o efeito (erro/extração) no **segundo** ponto.

Sinal: o campo é "sanitizado" no input mas usado cru depois. Teste payloads em
campos que viram filtros/relatórios.

## 2. Django: `FilteredRelation` (CVE, #3292573)

Nome de relação/alias controlável chega ao SQL sem validação:

```python
qs = Book.objects.annotate(**{user_data: FilteredRelation("author")}).select_related(user_data)
# user_data = 'author_join2"'  -> quebra o SQL
```

Teste: chaves de `annotate`/`select_related`/`values`/`order_by` controláveis.

## 3. Django: `Q._connector` (#3335709)

```python
Q(**{"is_admin":False, "username":"nonexistent", "_connector":") OR 1=1 OR ("})
```

O `_connector` vira o `WHERE ... AND/OR` sem validação → `OR 1=1`. Teste campos
que são repassados como `Q(**dict)`/filtros dinâmicos.

## 4. JSONField / column type (Django, Nextcloud)

- Django #2588426: `JSONField` KeyTransform com key não validada.
- Django #2646493: `values()`/`values_list()` com nome de campo.
- Nextcloud #3462991: **column type** controlável → SQL arbitrário.
- Nextcloud #508487: arbitrary SQL command injection.

Teste: `order_by`, `values`, `annotate`, `key` de JSON, tipo de coluna, nomes de
campo vindos do cliente.

## 5. LIKE / wildcard (#852306)

`LIKE '%input%'` com `%`/`_` do usuário altera a semântica (wildcard injection) —
pode enumerar/extrair. Teste `%`, `_`, e payloads que quebram o `LIKE`.

## 6. Confirmar

| Vetor | Prova |
|---|---|
| segunda ordem | erro/extração no 2º ponto |
| ORM `_connector` | `OR 1=1` retorna tudo |
| column type | SQL executado |
| LIKE | enumeração/erro |

## Evidência mínima (`record_finding`)

- `fluxo` (salvar→usar) ou `param` interno do ORM.
- `evidence`: o efeito no segundo ponto (erro/extração/`OR 1=1`), com o payload
  salvo visível.
- `control_evidence`: valor benigno não gerando efeito.
- `impact`: dados alcançados.

## Cobertura (`record_coverage`)

- `segunda-ordem` — campo salvo e reusado?
- `orm` — `_connector`/alias/values?
- `json/column` — key/tipo controlável?
- `like` — wildcard?

## Falsos positivos e kill signals

- Valor é parametrizado no segundo uso.
- ORM valida nomes de campo contra allowlist.
- `LIKE` escapado (`\%`).
- Erro de ORM genérico sem efeito SQL.
- `_connector` validado (`AND`/`OR` só).

## Orçamento e parada

- Para segunda ordem, mapeie onde o valor salvo é reusado.
- Para ORM, teste nomes de campo/`_connector`/`values` (não a URL).
- Prove o efeito no ponto real; sem isso, é hipótese.
