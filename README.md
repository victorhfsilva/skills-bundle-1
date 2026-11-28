# Skills Bundle — Bug Bounty & Offensive Web

Coleção de **skills** em Markdown para agentes de IA (Claude Code, opencode, etc.)
cobrindo o ciclo completo de um teste de segurança web/bug bounty: reconhecimento,
caça por classe de vulnerabilidade, validação, evidência e reporte.

Cada skill é um arquivo `.md` com frontmatter YAML (`title`, `tags`, `name`,
`description`, `upstream`, `kind`) seguido de instruções operacionais: quando
usar, regras de ouro, tabelas de payload/bypass, critérios de prova e gates de
triagem.

> ⚠️ **Uso autorizado apenas.** Todo o material pressupõe escopo e autorização
> explícitos (programa de bug bounty, contrato de pentest ou laboratório próprio).
> Não use contra sistemas sem permissão por escrito.

---

## Estrutura

```
skills-bundle/
├── core/            # Metodologia, triagem, reporte e arsenal (transversal)
├── access/          # Controle de acesso: BOLA/BFLA, RBAC, multi-tenant, SSO
├── authentication/  # Login, sessão, JWT, OTP/2FA, reset, rate limit, ATO
├── business/        # Lógica de negócio: preço, cupom, crédito, race condition
├── csrf/            # CSRF: token, SameSite, Origin, JSON/API, OAuth, WebSocket
├── disclousure/     # Information disclosure: APIs, cloud, CI/CD, sourcemaps
├── idor/            # IDOR/BOLA, cross-tenant, GraphQL, PII, import/export
├── misconfig/       # CORS, cache, clickjacking, GraphQL aberto, takeover
├── rce/             # Command injection, SSTI, desserialização, upload, JNDI
├── redir/           # Open redirect: allowlist, host header, OAuth, deeplinks
├── sqli/            # SQLi: error/union, blind, header, ORM, NoSQL, WAF bypass
└── xss/             # XSS: contexto, CSP, DOM/postMessage, blind, upload
```

**259 arquivos** organizados em **12 diretórios de categoria**. Cada diretório é
**autocontido**: contém as 11 skills `core-*` mais as skills específicas do seu
domínio. Isso permite carregar uma categoria inteira sem depender de caminhos
externos.

### Convenções de nome

| Prefixo | Significado |
|---|---|
| `core-` | Skill transversal (metodologia, triagem, reporte, arsenal) |
| `<categoria>-deteccao-e-metodologia` | Ponto de entrada da categoria: mapa de superfície e escolha de técnica |
| `<categoria>-triagem-e-impacto` | Critérios de severidade, prova mínima e disciplina de PoC |
| `<categoria>-*` | Técnicas específicas da classe de vulnerabilidade |

---

## Skills core (`core/`)

| Arquivo | Skill | Função |
|---|---|---|
| ` core-bb-methodology.md` | `bb-methodology` | Orquestrador mestre: fluxo não-linear em 5 fases + framework de raciocínio |
| `core-bug-bounty.md` | `bug-bounty` | Pipeline completo: recon → estudo → caça → validação → reporte |
| `core-bb-local-toolkit.md` | `bb-local-toolkit` | Caminhos locais de ferramentas, wordlists e clones |
| `core-security-arsenal.md` | `security-arsenal` | Payloads, tabelas de bypass, wordlists e padrões `gf` |
| `core-triage-validation.md` | `triage-validation` | 7-Question Gate, 4 gates pré-submissão, CVSS 3.1 |
| `core-report-writing.md` | `report-writing` | Templates e tom de reporte (H1/Bugcrowd/Intigriti/Immunefi) |
| `core-bugcrowd-reporting.md` | `bugcrowd-reporting` | Táticas específicas de Bugcrowd (VRT, severidade, rebuttals) |
| `core-evidence-hygiene.md` | `evidence-hygiene` | Captura de PoC e redação de cookies/PII |
| `core-redteam-mindset.md` | `redteam-mindset` | Disciplina de operador red team; quando *não* parar |
| `core-redteam-report-template.md` | `redteam-report-template` | Formato de entregável para cliente (não bug bounty) |
| `core-recon-scope-triage.md` | `recon-scope-triage` | Separa ativos reais de ruído de recon/ASM |

### Fluxo recomendado

1. **`bb-methodology`** — entender a fase atual e escolher o próximo passo.
2. **`recon-scope-triage`** — validar que os ativos pertencem ao alvo.
3. **`bug-bounty`** — conduzir a caça por classe.
4. **`<categoria>-deteccao-e-metodologia`** — mapear a superfície da classe.
5. **`security-arsenal`** — puxar payloads e bypasses quando necessário.
6. **`triage-validation`** — matar achados fracos antes de escrever.
7. **`evidence-hygiene`** — capturar e sanitizar a prova.
8. **`report-writing`** / **`bugcrowd-reporting`** — redigir a submissão.

---

## Categorias e técnicas

<details>
<summary><b>access/</b> — Controle de acesso (13 skills)</summary>

BFLA, BOLA/IDOR de objeto, detecção e mapa de papéis, bypass de verificação de
e-mail/SSO, escalação em RBAC, mobile/componentes exportados, multi-tenant e
convites, OAuth/SSO, reset de senha, provisioning/SAML/tokens de app, token/JWT/
sessão, WebSocket e bypass de borda, triagem e impacto.
</details>

<details>
<summary><b>authentication/</b> — Autenticação e conta (12 skills)</summary>

ATO por sessão/cookie, bypass de login client-side, credenciais expostas/
hardcoded, detecção e mapa de fluxo, OAuth/SSO trust, open redirect → token leak,
OTP/2FA bypass, reset de senha, rate limit/brute force, subdomain takeover e
cookie scope, JWT/claims, triagem e impacto.
</details>

<details>
<summary><b>business/</b> — Lógica de negócio (12 skills)</summary>

Assinatura/trial, crédito/saldo/wallet/payout, cripto/Web3, cupom/desconto,
detecção e modelo de negócio, limites/quotas, pagamento/gateway, preço/
quantidade/total, race condition/TOCTOU, referral/programas, verificação/etapas,
triagem e impacto financeiro.
</details>

<details>
<summary><b>csrf/</b> — Cross-Site Request Forgery (8 skills)</summary>

Cache e encadeamento, JSON/Content-Type/APIs, metodologia e fuzzing de ações de
estado, OAuth/SSO/login CSRF/account linking, Origin/Referer, SameSite/cookies/
cookie smuggling, tokens e bypass, WebSocket/deeplinks/mobile.
</details>

<details>
<summary><b>disclousure/</b> — Information disclosure (10 skills)</summary>

APIs/JSON, cache/sessão/memória, CI/CD/logs/repositórios, cloud/buckets/storage,
debug/actuator/monitoramento, GraphQL, metodologia e fuzzing, OSINT/PII,
servidor/misconfig/arquivos expostos, artefatos web/JS/sourcemaps.
</details>

<details>
<summary><b>idor/</b> — IDOR / BOLA (12 skills)</summary>

Account takeover, bypass e falsos positivos, cross-tenant e escalonamento
vertical, detecção e mapa de objetos, escrita/exclusão, GraphQL/node()/GID/
mutations, IA e conversas, identificadores e enumeração, import/export e
relações, PII, preço/lógica, não autenticado e arquivos/anexos.
</details>

<details>
<summary><b>misconfig/</b> — Má configuração (13 skills)</summary>

Actuator/debug, cache poisoning/deception, clickjacking, CMS/WordPress, CORS,
detecção e mapa de superfície, bypass de verificação de e-mail, GraphQL/API
aberta, headers/DNS/transporte (SPF/DMARC/TRACE/HSTS), exposição de painéis,
postMessage/token leak, subdomain takeover, triagem e impacto.
</details>

<details>
<summary><b>rce/</b> — Remote Code Execution (12 skills)</summary>

Argument injection, command injection, desserialização, detecção/canário/mapa de
sink, DevOps/middleware, upload/webshell, imagem/mídia, JNDI/Log4Shell, cadeias
SQLi/traversal/SSRF, SSTI, supply chain/CI-CD, triagem e impacto.
</details>

<details>
<summary><b>redir/</b> — Open Redirect (8 skills)</summary>

Bypass de allowlist/parsing de URL, detecção/canário/contexto, host header/
X-Forwarded-Host, impacto/encadeamento, OAuth/OIDC/SSO (redirect_uri), path
traversal/normalização, payloads e prova, protocolos customizados/deeplinks.
</details>

<details>
<summary><b>sqli/</b> — SQL Injection (9 skills)</summary>

Blind (boolean/time) e OOB, detecção e contexto, error/union, GraphQL/NoSQL/
motores de busca, headers/cookies, segunda ordem/ORM, stacked queries/escrita de
arquivo/RCE, triagem e impacto, WAF e bypass de filtros.
</details>

<details>
<summary><b>xss/</b> — Cross-Site Scripting (18 skills)</summary>

Atributos/URLs, blind/OOB, bypass de encoding em JS, bypass de tags/filtros,
cookies refletidos/cookie smuggling, CSP bypass, CSP form-action, CSP gadgets,
dangling markup/base, detecção e contexto, exfiltração e impacto, import/UUID/
cache, ofuscação/schemes, payloads e execução, DOM via postMessage, prototype
pollution, renderizadores de texto, uploads/filename.
</details>

---

## Como usar

### Como skills de agente

Copie o diretório desejado para o local de skills do seu agente, por exemplo:

```bash
# opencode
cp -r xss ~/.config/opencode/skills/

# Claude Code (projeto)
mkdir -p .claude/skills && cp -r xss .claude/skills/
```

O agente passa a carregar as skills pelo `description` do frontmatter quando o
contexto casar (ex.: “testar XSS”, “analisar IDOR em GraphQL”).

### Como referência manual

Os arquivos são legíveis isoladamente. Para uma sessão de caça:

1. Abra `core/core-bug-bounty.md` (visão do pipeline).
2. Abra `<categoria>/<categoria>-deteccao-e-metodologia.md`.
3. Consulte as técnicas específicas conforme o contexto encontrado.
4. Feche com `core/core-triage-validation.md` antes de qualquer reporte.

### Carregando uma categoria inteira

Como cada categoria já inclui as skills `core-*`, você pode apontar o agente para
um único diretório e ele terá metodologia + técnicas no mesmo escopo.

---

## Princípios embutidos no material

- **Impacto primeiro** — “um atacante consegue fazer isso *agora* e causa dano
  real?” Se não, não é achado.
- **Prova, não teoria** — “poderia” não é vulnerabilidade; demonstre o efeito.
- **Um achado por vez** — valide e mate rápido o que não passa nos gates.
- **Disciplina de PoC** — canário único, prova mínima, redação de PII/cookies.
- **Contexto define severidade** — a classe da vuln não dita o impacto sozinha.
- **Escopo antes de tudo** — confirme propriedade do ativo antes de testar.

---

## Observações

- `core-bb-methodology.md` está armazenado com um espaço inicial no nome em todos
  os diretórios (` core-bb-methodology.md`). Se o seu carregador de skills não
  lidar com isso, renomeie para `core-bb-methodology.md`.
- O diretório `disclousure/` mantém essa grafia; ajuste se sua ferramenta exigir
  `disclosure`.
- Conteúdo parcialmente derivado de fontes públicas e experiência de operador
  (ver campo `upstream` no frontmatter de cada arquivo).
