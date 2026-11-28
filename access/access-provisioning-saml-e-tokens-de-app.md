---
title: Access Control — Provisionamento, SAML e tokens de app
tags: [access, scim, saml, provisioning, github-apps, scoped-token, okta, sso, assinatura, trust]
upstream: hexbrainai.com (HackerOne #3178999 HackerOne SCIM, #2579939 GitHub SAML, #1711938 GitHub Apps, #1901040 GitHub SSH CA, #498964 GitLab tickets, #759454 DataStax helpdesk)
---

# Access Control — provisionamento, SAML e tokens de app

> Sistemas de **provisionamento** (SCIM), **SAML** e **tokens de app** criam
> identidades e confiança programaticamente. Uma checagem faltando ali vira
> takeover em escala, porque a confiança é automática.

## Quando usar

- SSO empresarial com **SCIM provisioning** (Okta/Azure), SAML, ou "verificar
  domínio".
- Tokens de **GitHub Apps**/OAuth apps de escopo.
- Helpdesk/suporte que cria ou vincula contas.
- Certificados SSH (CA) e extensões de login.

## 1. SCIM: sequência de provisionamento → takeover

HackerOne #3178999: com domínio verificado + SSO, a ordem das operações no SCIM
permitia assumir contas existentes:

1. crie usuário `attacker@verified.com` no Okta;
2. importe usuários (o import casa por **username**, não por e-mail);
3. atribua a conta da vítima ao usuário criado;
4. troque o e-mail para `victim@verified.com`;
5. **reset de senha** (sem notificar a vítima) → login.

A falha: o provisionamento casa a identidade por `username` e permite alterar o
`email` para o da vítima **sem verificação**, e o reset não notifica.

Teste: no SCIM, crie usuário, altere `email` para o de B, faça reset, tente login.

## 2. Bypass de assinatura SAML

GitHub #2579939 (CVE-2024-6800): verificação de assinatura SAML bypassável →
logar como **qualquer** usuário (sob certas condições). Ver `hunt-saml` para XSW,
comment injection, signature stripping.

Teste: manipule a assertion (relocar elemento assinado, alterar NameID) e veja se
o SP aceita.

## 3. Tokens de app com escopo ignorado

GitHub #1711938: `Scoped-User-To-Server` tokens obtinham acesso **total** aos
projetos do usuário no GraphQL v2. Padrão: o escopo do token não é aplicado.

Teste: token de escopo mínimo → chamar recurso de escopo amplo.

## 4. SSH CA / extensão de login

GitHub #1901040: autenticação por **SSH certificate authority** com
`extension:login@github.com=username` permitia empurrar para os gists de qualquer
usuário (faltou checagem). Padrão: certificado forja o `username` e o serviço
confia.

## 5. Helpdesk / Ticket Trick

GitLab #498964: recurso do Zendesk (CC + campos) permitia criar conta/identidade
via ticket para acessar apps internos (`redash/prometheus/dashboards.gitlab.com`).
DataStax #759454: helpdesk takeover.

Padrão: e-mail/suporte cria ou vincula conta confiando no remetente/destinatário.
Teste enviar ticket que resulte em criação/verificação de conta.

## 6. Confirmar

| Prova | Como |
|---|---|
| SCIM | login na conta de B após trocar e-mail |
| SAML | assertion forjada aceita → identidade B |
| token de app | recurso fora do escopo acessível |
| SSH CA | push/leitura em recurso de B |
| helpdesk | conta/app interno acessível |

## Evidência mínima (`record_finding`)

- `sistema` (SCIM/SAML/app token/helpdesk) + a etapa manipulada.
- `evidence`: acesso à conta/recurso de B (login, `GET /me`, push).
- `control_evidence`: a mesma operação sem a manipulação (deve falhar/negar).
- `chain`: provisionamento → troca → reset → login.

## Cobertura (`record_coverage`)

- `scim` — ordem/`username` vs `email`?
- `saml` — assinatura validada?
- `app-token` — escopo aplicado?
- `ssh-ca` — `extension:login` checada?
- `helpdesk` — cria/víncula conta?

## Falsos positivos e kill signals

- Provisionamento casa por **e-mail verificado** e exige verificação.
- SAML rejeita assertion alterada (assinatura + audience).
- Token de escopo mínimo retorna 403 no recurso amplo.
- Reset notifica a vítima / exige confirmação.
- Helpdesk não cria conta nem altera identidade.

## Orçamento e parada

- Precisa de domínio verificado + SSO configurado; sem isso, o SCIM não reproduz.
- Prove o login na conta de B controlada; não assuma conta real.
- Se a assinatura SAML é validada e o escopo aplicado, registre `protegido`.
