---
title: Misconfig — CMS e WordPress (instalação exposta, traversal)
tags: [misconfig, wordpress, cms, setup-config, instalacao, unzip, traversal, wp-admin, plugins]
upstream: hexbrainai.com (HackerOne #1626205 DoD WordPress setup, #205481 WordPress unzip traversal, #222692 WordPress TRACE, #964550 Shopify avatar XSS)
---

# Misconfig — CMS e WordPress (instalação exposta, traversal)

> CMS mal configurado entrega desde RCE (instalador aberto) até escrita de arquivo
> (traversal de unzip) e XSS. O alvo é o **estado de instalação/atualização** que
> ficou exposto.

## Quando usar

- Recon identifica WordPress/Joomla/Drupal (`/wp-admin`, `/wp-login.php`,
  `/wp-json`, `readme.html`).
- Páginas de instalação/setup acessíveis (`setup-config.php`).
- Funcionalidades de upload/unzip (temas, plugins, importadores).

## 1. Instalador exposto → RCE (WordPress)

DoD #1626205: `wp-admin/setup-config.php` acessível permitia **instalar** o
WordPress apontando para um MySQL do atacante (`freemysqlhosting.net`) →
credenciais de admin → `wp-login.php` → RCE via tema/plugin.

Passos:

1. Acesse `/wp-admin/setup-config.php` (ou `/wp-admin/install.php`).
2. Configure um MySQL **seu** (host público) e complete a instalação.
3. O WordPress grava `wp-config.php` no alvo com seu admin.
4. Logue em `/wp-login.php` e suba um plugin/tema malicioso → RCE.

Prova: login admin + (se autorizado) um arquivo de canário. **Não** suba webshell
em produção de terceiros; prove o acesso admin.

## 2. Traversal de unzip

WordPress #205481: `unzip_file` com path traversal — um arquivo `.zip` com
`../../` escreve fora do diretório alvo → sobrescreve arquivos (config, PHP) →
potencial RCE.

```bash
# zip com entrada maliciosa
zip payload.zip ../../wp-content/mu-plugins/x.php
```

Sinal: endpoint de upload de tema/plugin/import que descompacta sem validar
caminhos (ver `hunt-file-upload` e `rce-file-upload-webshell`).

## 3. Superfície de CMS (checklist)

```bash
# versão e plugins
curl -s https://ALVO/readme.html | grep -i version
curl -s https://ALVO/wp-json/wp/v2/users          # enumeração de usuários
curl -s https://ALVO/wp-content/plugins/          # listagem habilitada?
curl -s https://ALVO/xmlrpc.php                   # pingback/brute
```

- `wp-json/wp/v2/users` → usuários (enumeração).
- `/xmlrpc.php` → brute force/amplificação.
- diretório de plugins listável → versões vulneráveis.
- `debug.log` / `wp-config.php~` expostos.

## 4. Impacto e severidade

| Achado | Severidade |
|---|---|
| Instalador aberto + admin obtido | Critical (RCE) |
| Unzip traversal com escrita em webroot | High/Critical |
| Enumeração de usuários + xmlrpc sem rate limit | Low/Medium |
| Plugin desatualizado com CVE explorável | varia |

## Evidência mínima (`record_finding`)

- `url` do instalador/unzip + versão do CMS.
- `evidence`: tela de instalação acessível, ou login admin obtido, ou o arquivo
  escrito fora do diretório (com canário).
- `control_evidence`: o mesmo caminho já instalado (`setup-config.php` redireciona
  para o app) — mostra que ali deveria estar bloqueado.
- `impact`: admin/RCE/escrita.

## Cobertura (`record_coverage`)

- `versao` — CMS e plugins?
- `instalador` — setup acessível?
- `unzip` — traversal testado?
- `enum` — usuários/plugins expostos?
- `impacto` — admin/RCE?

## Falsos positivos e kill signals

- `setup-config.php` **redireciona** para o app (já instalado) → protegido.
- Unzip valida caminhos / roda em sandbox.
- `wp-json/users` desabilitado ou só admins.
- Versão atualizada sem CVE aplicável.
- Página de instalação atrás de auth/IP allowlist.

## Orçamento e parada

- Cheque instalador e versão primeiro; são os de maior impacto.
- Prove acesso admin; **não** instale webshell/persistência em produção alheia.
- Se o CMS está atualizado e o instalador bloqueado, registre e siga.
