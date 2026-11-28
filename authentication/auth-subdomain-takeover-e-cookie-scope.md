---
title: Auth — Subdomain takeover como bypass de autenticação
tags: [auth, subdomain-takeover, sso, cookie-scope, cloudfront, cname, session-hijack, ato]
upstream: hexbrainai.com (HackerOne #219205 Uber saostatic, #335330 Roblox, #265943 Snapchat SSO tokens, #772118 Mail.ru client auth)
---

# Auth — subdomain takeover como bypass de autenticação

> Um subdomínio tomado não é só phishing: se o SSO usa **cookie compartilhado em
> `*.dominio`**, o subdomínio do atacante recebe o cookie de sessão do IdP →
> autenticação bypass em todos os SPs. A prova é o cookie de B chegando ao seu
> host e reusado no SP.

## Quando usar

- Você encontrou um subdomain takeover (ver
  `misconfig-subdomain-takeover`).
- O SSO usa cookies com `Domain=.dominio.com` (compartilhados entre subdomínios).
- Existe um IdP central (`auth.dominio.com`) e vários SPs (`*.dominio.com`).

## 1. A cadeia (Uber #219205)

1. `saostatic.uber.com` era CNAME para CloudFront **não reivindicado** →
   takeover (você serve conteúdo sob o subdomínio).
2. O SSO de Uber (`auth.uber.com`) emitia **session cookies compartilhados** para
   `*.uber.com`.
3. A vítima autenticada visita a página do atacante em `saostatic.uber.com` → o
   cookie `_csid` (escopo `.uber.com`) é enviado ao atacante.
4. O atacante reusa o cookie para impersonar a vítima em `riders.uber.com`,
   `partners.uber.com`, etc.

## 2. Por que funciona

- Cookie de sessão do IdP tem `Domain=.dominio.com` (não host-only).
- O SP confia no cookie do IdP sem binding de origem/IP.
- O subdomínio tomado está no mesmo escopo de cookie.

## 3. Testar a cadeia

```bash
# 1. confirme o takeover
dig +short CNAME sub.alvo.com      # provedor removível
curl -sI https://sub.alvo.com/     # erro do provedor

# 2. veja o escopo do cookie de sessão do IdP
curl -sI https://auth.alvo.com/ | grep -i set-cookie   # Domain=.alvo.com?

# 3. sirva JS no subdomínio que faz callback com o cookie (na sua conta de teste)
# document.cookie já inclui cookies não-HttpOnly de .alvo.com
```

Na conta de teste, autentique no IdP, visite o subdomínio tomado e veja se o
cookie chega ao seu listener. Reuse-o em outro SP.

## 4. Variantes

- **Snapchat #265943**: roubo de tokens de SSO via subdomínio.
- **Roblox #335330**: subdomain takeover → auth bypass.
- **Mail.ru #772118**: client auth bypass em `c-api.city-mobil.ru`.

## 5. Mitigações (para triagem)

- Cookie `__Host-`/host-only (sem `Domain` amplo).
- Binding de sessão a IP/dispositivo (Uber adicionou IP restriction após #219205).
- Remover CNAME órfão / reivindicar o recurso.

## 6. Confirmar

| Prova | Como |
|---|---|
| takeover | conteúdo do atacante sob `sub.alvo.com` |
| cookie no escopo | `Set-Cookie: ...; Domain=.alvo.com` |
| hijack | cookie de B chega ao listener |
| reuso | cookie autentica em SP de B |

## Evidência mínima (`record_finding`)

- `subdomain` tomado + CNAME + escopo do cookie do IdP.
- `evidence`: cookie de B recebido no listener **e** acesso a um SP como B com
  ele.
- `control_evidence`: o SP rejeitando um cookie inválido; e o cookie sendo
  host-only (sem escopo amplo) num fluxo protegido.
- `impact`: quais SPs de B ficam acessíveis.

## Cobertura (`record_coverage`)

- `takeover` — subdomínio tomado?
- `cookie-scope` — `Domain=.alvo.com`?
- `hijack` — cookie no listener?
- `reuso` — SP autenticado como B?
- `binding` — há IP/dispositivo?

## Falsos positivos e kill signals

- Cookie é host-only (`__Host-`, sem `Domain`).
- SSO exige binding de IP/dispositivo.
- Subdomínio tomado está **fora** do escopo do cookie.
- Cookie é `HttpOnly` + `SameSite=Strict` e não acessível.
- SP rejeita o cookie reusado.

## Orçamento e parada

- Só vale se o cookie for de escopo amplo; sem isso, o takeover é phishing.
- Prove com conta controlada; não capture cookie real de terceiro.
- Se há binding de IP, registre a limitação.
