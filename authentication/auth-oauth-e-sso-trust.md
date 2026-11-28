---
title: Auth — OAuth, SSO e confiança no provedor
tags: [auth, oauth, sso, callback, origin, digits, email-trust, idp, token, ato]
upstream: hexbrainai.com (HackerOne #922456 GitLab OAuth, #129873 Digits origin, #114169 Digits HPP, #168116 Digits bridge, #110293 Periscope callback, #202781 Uber FB token, #223014 Uber SAML)
---

# Auth — OAuth, SSO e confiança no provedor

> OAuth/SSO move a confiança para o **callback** e para o **e-mail do IdP**. Falha
> quando o callback não valida origem/estado, quando o bridge de origem é
> manipulável, ou quando o SP confia que o IdP verificou o e-mail (sem verificar).

## Quando usar

- "Login com X" (GitLab, Google, Apple, Facebook, Digits/Twitter), SSO
  empresarial.
- Fluxos com `code`, `state`, `redirect_uri`, `origin`, `postMessage` de login.
- Integrações OAuth de terceiros (apps de partner).

## 1. E-mail do IdP não verificado (trust bypass)

GitLab #922456: o GitLab **não verificava** o e-mail no `/oauth/authorize`; um app
de terceiro (LaravelShift) que confiava no GitLab aceitava login de uma conta
**não verificada** com o e-mail da vítima → ATO no terceiro.

```
1. crie conta GitLab com e-mail da vítima (não confirme)
2. "Sign in with GitLab" no app que confia no GitLab
3. o app assume e-mail verificado -> entra como vítima
```

Teste: crie conta no IdP com e-mail da vítima **sem verificar** e faça SSO no SP.

## 2. Validação de origem no bridge (Digits)

- Digits #129873: `String.prototype.search(t.origin)` sem âncora →
  `www.d.gits.co` casa `digits.com` → associar telefone do atacante → ATO.
- #114169: bypass de host validation via **HPP**.
- #168116: validação insuficiente no **Digits bridge**.

Teste: `Origin`/`postMessage` com domínio que **contém** o domínio confiável
(`atacante.com` vs `dominio.com.atacante.com`), `search`/`indexOf`/`includes` sem
âncora.

## 3. Callback OAuth insuficiente

Periscope #110293: callback OAuth sem validação suficiente → ATO. Uber #202781:
cadeia de bugs para vazar token OAuth do Facebook. Teste:
- `redirect_uri` manipulável (ver `access-oauth-e-sso-flows`);
- `state` ausente/estático;
- callback aceita `code` de outra sessão (CSRF de OAuth → link de conta).

## 4. SAML

Uber #223014: SAML auth bypass em `uchat.uberinternal.com`. Ver `hunt-saml`
(XSW, comment injection, signature stripping).

## 5. Confirmar

| Falha | Prova |
|---|---|
| e-mail trust | SSO entra na conta de B (e-mail não verificado) |
| origin bridge | telefone/token associado à conta de B |
| callback | `code` de B trocado por token → conta de B |
| SAML | assertion forjada → identidade B |

## Evidência mínima (`record_finding`)

- `fluxo` OAuth/SSO + o elo (email-trust/origin/callback/SAML).
- `evidence`: sessão de B no SP, ou conta de B no terceiro.
- `control_evidence`: o SP rejeitando e-mail não verificado / origin do atacante.
- `impact`: conta de B.

## Cobertura (`record_coverage`)

- `email-trust` — IdP verifica e-mail?
- `origin` — validação com âncora?
- `callback` — `state`/`redirect`/`code`?
- `saml` — assinatura validada?
- `ato` — B confirmado?

## Falsos positivos e kill signals

- SP exige `email_verified` do IdP.
- Origin validada por `equals`/allowlist exata.
- `state` + PKCE presentes; `code` de uso único.
- SAML rejeita assertion alterada.
- Você entrou numa conta **sua**.

## Orçamento e parada

- Teste email-trust primeiro (frequente e barato); depois origin/callback.
- A prova é a conta de B no SP/terceiro; sem ela, registre o primitivo.
- Use contas de teste; não assuma conta real.
