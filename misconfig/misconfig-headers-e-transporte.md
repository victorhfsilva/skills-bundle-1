---
title: Misconfig — Headers, DNS e transporte (SPF/DMARC/TRACE/HSTS)
tags: [misconfig, spf, dmarc, dkim, hsts, trace, host-header, caa, email-spoofing, dns]
upstream: hexbrainai.com (HackerOne #1030042 Malwarebytes SPF/DMARC, #981824 Basecamp hey.com SPF, #222692 WordPress TRACE, #278095 HackerOne invalid host)
---

# Misconfig — headers, DNS e transporte

> Esta classe é onde mais se reporta **ruído**. O que paga: spoofing de e-mail
> **entregue na caixa de entrada**, TRACE que reflete cookie, host inválido aceito,
> domínio que envia e-mail em nome de outro. O resto (sem CAA, sem HSTS sem MitM)
> é best-practice.

## Quando usar

- Recon de DNS/e-mail: SPF, DMARC, DKIM, `MX`, `helo`.
- Servidor web: `TRACE`, `Host` arbitrário, HSTS, redirects.
- Você precisa decidir se a ausência de header é achado ou ruído.

## 1. SPF/DMARC e spoofing de e-mail

Malwarebytes #1030042: `mb-cosmos.com` sem SPF nem DMARC → e-mail spoofado
entregue direto na inbox. Basecamp #981824: `helpscoutemail.com` com permissão
SPF para enviar em nome de `hey.com` + reuso de endereço → spoof de endereços
`hey.com`.

```bash
dig +short TXT alvo.com | grep -i spf
dig +short TXT _dmarc.alvo.com
dig +short TXT default._domainkey.alvo.com
```

Regra de ouro: **sem prova de entrega na inbox, não é achado.** Enviar de um
domínio sem SPF só é falha se a mensagem chega (não cai em spam/quarentena) e o
remetente é o domínio da vítima.

```bash
# valide SPF/DMARC com ferramentas
# DMARC p=none -> monitoramento; p=reject/quarantine -> protegido
```

## 2. TRACE habilitado (XST)

WordPress #222692: `TRACE` habilitado em `plugins.trac.wordpress.org` → Cross-Site
Tracing. TRACE reflete a requisição inteira, incluindo cookies (se o navegador
permitir), viabilizando XST com XSS/Java.

```bash
curl -s -X TRACE https://ALVO/ -H "Cookie: session=canary93471" -D -
```

Se o corpo reflete o cookie → XST possível. Impacto depende de haver um vetor
para disparar TRACE (navegador moderno bloqueia TRACE via XHR). Sem esse vetor, é
Low.

## 3. Host header / validação de host

HackerOne #278095: `/redirect` aceitava host inválido. Host header mal validado
pode levar a:

- **password reset poisoning** (link com host do atacante) → ATO
  (`hunt-host-header`);
- cache poisoning (host não chaveado);
- SSRF de roteamento.

```bash
curl -sI https://ALVO/ -H "Host: canary-93471.example"
curl -s "https://ALVO/redirect?url=//canary-93471.example"
```

## 4. HSTS / CAA / segurança de transporte

| Item | Quando é achado |
|---|---|
| HSTS ausente | só se houver MitM posicionado (raro em bounty) |
| CAA ausente | best-practice, não pagam |
| Certificado expirado/ inválido | Low, salvo interceptação |
| Redirect HTTP→HTTPS ausente | Low |

Só escale se houver impacto demonstrável (ex.: downgrade explorável com posição
de rede).

## 5. Impacto e severidade

| Achado | Severidade |
|---|---|
| SPF/DMARC ausente + spoof **entregue** | Medium/High |
| Domínio envia em nome de outro (SPF amplo) | High |
| TRACE + vetor de disparo | Medium |
| Host header → reset poisoning (ATO) | High/Critical |
| HSTS/CAA ausentes sem impacto | Informativo (não reportar) |

## Evidência mínima (`record_finding`)

- `registro`/`header` observado (TXT SPF, `_dmarc`, resposta TRACE, host aceito).
- `evidence`: para spoof, a mensagem **recebida** (headers `From`/`Return-Path`)
  mostrando entrega; para TRACE, o corpo com o cookie refletido.
- `control_evidence`: um domínio irmão **protegido** (`p=reject`, TRACE 405) ou a
  mesma requisição sem o gatilho.
- `impact`: spoof entregue / cookie refletido / reset poisoning.

## Cobertura (`record_coverage`)

- `spf`/`dmarc`/`dkim` — presentes e política?
- `entrega` — e-mail spoofado chegou à inbox?
- `trace` — TRACE reflete?
- `host` — host arbitrário aceito?
- `transporte` — HSTS/redirect (com impacto?).

## Falsos positivos e kill signals

- SPF/DMARC ausentes mas o e-mail cai em **spam** (provedor filtra) → não é
  achado.
- `DMARC p=none` é monitoramento, não "sem proteção" necessariamente.
- TRACE habilitado sem vetor de disparo → Low/informativo.
- HSTS/CAA ausentes sem MitM → best-practice.
- Host aceito mas o app usa host fixo no reset (sem poisoning).

## Orçamento e parada

- Priorize SPF/DMARC **com prova de entrega** e host→reset poisoning.
- Não reporte ausência de CAA/HSTS sem impacto.
- Um e-mail spoofado entregue basta; não faça campanha.
