---
title: IDOR → Account Takeover
tags: [idor, ato, account-takeover, email-change, senha, sessao, cookie, secondary-user, password-reset]
upstream: hexbrainai.com (HackerOne #876300 Starbucks, #915114 Automattic, #1250037 Stripe, #415081 PayPal, #3154983 Mozilla, #843160 Mail.ru, #2382484 Mozilla)
---

# IDOR → Account Takeover

> IDOR sozinho vaza ou altera um objeto. Ele vira **Critical** quando o objeto é
> a **identidade** da vítima: e-mail, senha, sessão, fator de auth ou o vínculo de
> login. A pergunta é: consigo, a partir da minha sessão, mudar *quem a vítima é*
> ou *como ela entra*?

## Quando usar

- Existe fluxo de **troca de e-mail**, **troca de senha**, **reset**, **MFA**,
  **vínculo de login social/OAuth**.
- Endpoints de "perfil", "conta", "usuários secundários", "sessões",
  "dispositivos", "chaves de segurança".
- Você já tem um IDOR de escrita (`idor-escrita-e-exclusao`) e quer a cadeia ATO.

## 1. Troca de e-mail por IDOR

O caminho mais direto: alterar o e-mail da vítima para um que você controla.

- Stripe #1250037: o fluxo de troca de e-mail em `indiehackers.com` era vulnerável
  a IDOR → o atacante trocava o e-mail da conta para o seu e **assumia a conta**
  em certos casos. Correção: exigir autenticação em ações de conta.
- LinkedIn #1734639 / Autodesk #2965357: `id` no update de perfil alterava dados
  de outra pessoa.

Teste:

```http
POST /api/account/email
Cookie: session=SESSAO_A
{"id": "ID_DA_VITIMA", "email": "atacante@evil.tld"}
```

Se o backend usa o `id` do corpo em vez da sessão, a vítima tem o e-mail trocado
para o seu → reset de senha passa a cair na sua caixa.

## 2. Troca de senha / reset por IDOR

- Mail.ru #843160: **ATO via reset de senha** em `cups.mail.ru` (o fluxo de reset
  aceitava referência de outro usuário).
- Procure `user_id`/`account_id`/`email` no corpo do reset e do "set password".

```http
POST /api/account/password
{"user_id": "ID_DA_VITIMA", "new_password": "..."}
```

Se aceita o `user_id` da vítima com a sua sessão → ATO completo.

## 3. Reuso de sessão / cookie entre sites irmãos

Starbucks #876300: um site alternativo compartilhava **banco e credenciais de
cookie** com `card.starbucks.com.sg`. Explorando um endpoint no site alternativo,
o atacante copiava o valor do `PHPSESSID` e o usava no site principal para ver
dados, **trocar a senha e assumir a conta**.

Teste:

- procure domínios irmãos que compartilham cookies/DB;
- copie o cookie de sessão de um site para outro;
- verifique se a sessão é aceita no domínio "principal" com mais privilégios.

## 4. Sessão mal-vinculada (session misbinding)

Mozilla #3154983: o endpoint `POST /v1/account/destroy` aceitava um `authPW`
(e dados) colhidos de **outra conta** e executava a ação com a sessão do
atacante → apagava a conta da vítima.

Padrão: o servidor valida *que* há uma sessão, mas **não** que os dados de
autenticação pertencem àquela sessão. Troque o `authPW`/token/`user_id` do corpo
pelo da vítima e mantenha a sua sessão.

## 5. Usuários secundários e vínculos de login

PayPal #415081: dono de uma conta Business podia **adicionar usuários
secundários de outras contas** → o novo usuário ganhava login na conta alvo.
Sempre teste endpoints de "convidar/adicionar membro/secundário" com o ID de
outra conta.

## 6. Cadeia de ATO (como registrar)

| Passo | Prova |
|---|---|
| 1. IDOR de escrita no e-mail | B tem e-mail trocado para o do atacante |
| 2. Reset de senha | e-mail de reset chega ao atacante |
| 3. Login como vítima | atacante acessa a conta de B |

Registre a cadeia **inteira** com capturas de cada passo. ATO sem o passo final
(login como vítima) é `high`, não `critical`.

## Evidência mínima (`record_finding`)

- `chain`: IDOR → troca de e-mail/senha/sessão → login como vítima.
- `evidence`: requisição com ID/token da vítima + resposta de sucesso; captura do
  e-mail de reset no seu controle; login final na conta de B.
- `control_evidence`: a mesma ação com o seu próprio ID (comportamento normal).
- `impact`: acesso à conta de B comprovado (não "poderia").

## Cobertura (`record_coverage`)

- `email-change` — troca de e-mail de B por IDOR?
- `password` — troca/reset de senha de B?
- `session` — cookie/sessão reusável entre sites ou mal-vinculada?
- `secondary-user` — adicionar usuário/vínculo em conta de B?
- `chain-completa` — login como B comprovado?

## Falsos positivos e kill signals

- Troca de e-mail exige **confirmação no e-mail antigo** → sem ATO direto.
- Reset exige token enviado à vítima e você não o recebe → cadeia quebrada.
- Sessão copiada expira/é rejeitada no domínio principal.
- `authPW`/token rejeitado por binding de sessão no backend.
- "Adicionar secundário" só funciona dentro da sua própria conta.

## Orçamento e parada

- Prova mínima de ATO: você **loga** na conta controlada B. Sem isso, é IDOR de
  escrita, não ATO.
- Use sempre uma conta B **sua** como vítima; nunca assuma conta real de terceiro.
- Se o fluxo exige confirmação no e-mail antigo, registre a limitação e volte para
  o IDOR de escrita.
