---
title: Auth — Rate limit e brute force de autenticação
tags: [auth, rate-limit, brute-force, otp, xff, lockout, throttle, brute, enumeration]
upstream: hexbrainai.com (HackerOne #2627062 Acronis XFF, #1075827 TikTok code, #751604 NordVPN, #2915502 XVIDEOS, #671119 Mail.ru recovery, #3160210 Lichess lockout, #922418 Mail.ru SMS)
---

# Auth — rate limit e brute force de autenticação

> Sem limite de tentativas, o segundo fator (6 dígitos) cai em minutos. O alvo é o
> endpoint que valida senha/OTP/código de recuperação. A prova é acertar o
> segredo por força bruta e abrir a sessão — com disciplina para não causar DoS.

## Quando usar

- Login, validação de OTP/2FA, código de recuperação, PIN, código SMS.
- Endpoint aceita tentativas sem lockout/CAPTCHA/throttle.
- Você quer bypass de IP restriction/rate limit por header.

## 1. Medir o limite (sem abusar)

```bash
# 10 tentativas erradas: há throttle/lockout?
for i in $(seq 1 10); do
  curl -s -o /dev/null -w "%{http_code} %{time_total}\n" \
    -X POST https://ALVO/api/login -d "user=v&pass=wrong$i"
done
```

Sinais: sempre `200/401` sem atraso = **sem limite**; após N tentativas `429`/
lockout = protegido. Não dispare centenas sem confirmar.

## 2. OTP de 6 dígitos (keyspace 10^6)

- TikTok #1075827: código de verificação sem rate limit → brute force.
- Mail.ru #922418: SMS brute force → ATO.

Se não há lockout, 1M tentativas é viável com concorrência; para **provar**,
basta demonstrar ausência de limite + acertar o código de uma conta controlada
(peça o OTP de B e brute force até o valor real).

## 3. Bypass de rate limit por header

Acronis #2627062: rate limit bypassado com `X-Forwarded-For` (o backend confiava
no header). Rotacione o header para "novo IP":

```http
X-Forwarded-For: 10.0.0.<n>
X-Real-IP: 10.0.0.<n>
X-Client-IP: 10.0.0.<n>
```

Ver `access-websocket-e-bypass-de-controles`.

## 4. Recuperação sem limite

- pixiv #703972: código de reset sem limite.
- NordVPN #751604: forgot password sem rate limit.
- Mail.ru #671119: brute force de **recovery code**.

## 5. Account lockout / DoS (o outro lado)

Lichess #3160210: throttle permitia **lockout de contas** controlado pelo
atacante (DoS). Isso é um achado diferente (disponibilidade), não ATO.

## 6. Enumeração de usuário

Resposta/tempo diferente para usuário válido vs inválido → enumeração (Medium).
Ver `hunt-brute-force`.

## 7. Confirmar

| Prova | Como |
|---|---|
| sem limite | N tentativas sem 429/lockout |
| brute force OTP | código de B acertado → sessão de B |
| XFF bypass | limite contornado com header |
| enumeração | diferença válido/inválido |

## Evidência mínima (`record_finding`)

- `endpoint` + o segredo testado (senha/OTP/PIN) + número de tentativas.
- `evidence`: ausência de throttle (sequência de respostas) **e** o acerto (sessão
  de B) para OTP.
- `control_evidence`: um endpoint com rate limit funcionando (429) para contraste.
- `impact`: conta de B / enumeração.

## Cobertura (`record_coverage`)

- `limite` — há throttle/lockout?
- `otp` — brute force viável?
- `xff` — bypass por header?
- `recuperacao` — reset sem limite?
- `enum` — enumeração?

## Falsos positivos e kill signals

- `429`/lockout após poucas tentativas.
- CAPTCHA após N falhas.
- Código de uso único e curta expiração + limite.
- IP restriction real (XFF ignorado).
- "Sem limite" mas o código é de 32+ chars (inviável).

## Orçamento e parada

- Confirme ausência de limite com **poucas** tentativas; não faça DoS.
- Para OTP, prove com conta B controlada (peça o OTP e acerte).
- Se há lockout/CAPTCHA, registre `protegido` e pare.
