---
title: IDOR em IA, conversas e chatbots
tags: [idor, ia, llm, chatbot, conversa, chat-history, copilot, conversa-id, rag, cross-tenant]
upstream: hexbrainai.com (HackerOne #2218334 HackerOne Copilot, #3734326 Rocket.Chat, #3799010 Nextcloud, #2381816 Tools for Humanity)
---

# IDOR em IA, conversas e chatbots

> Features de IA guardam o histórico em **conversas com ID**. Se o backend busca a
> conversa pelo ID enviado sem checar o dono, um usuário lê ou apaga o chat de
> outro — e o chat pode conter PII, prompts internos e dados de negócio. É o
> "IDOR + chatbot" que o `core-bug-bounty.md` lista como High.

## Quando usar

- O produto tem **Copilot, assistente, chatbot, "Ask AI"**, histórico de
  conversas, threads, mensagens de bot.
- Você vê `conversation_id`, `llm_conversation.id`, `thread_id`, `message_id`,
  `roomId`, `taskId` no tráfego.
- Endpoints de **tradução automática**, resumo, "continuar conversa", callback de
  bot.

## 1. Histórico de conversa por ID

HackerOne Copilot #2218334: a mutation `DestroyLlmConversation` apagava a conversa
de **outro** usuário a partir do `llm_conversation.id`. O mesmo ID serve para
**ler** o histórico (via query equivalente).

Passos:

1. Crie uma conversa sua e capture o `id` (`data.newConversation.llm_conversation.id`).
2. Crie uma conversa com a conta B (vítima controlada).
3. Com a sessão de A, chame a query/mutation com o `id` de B.
4. Veja se retorna o histórico de B ou se a conversa de B desaparece.

## 2. Chat/mensagens de terceiros (DDP, API de bot)

- Rocket.Chat #3734326: o método `autoTranslate.translateMessage` expunha
  **mensagens privadas** sem autenticação nem checagem de acesso à sala. O
  `IMessage`/`roomId` era o eixo; `canAccessRoomAsync` não era aplicado.
- Nextcloud #3799010: `TaskProcessing` callback permitia injetar mensagens em
  conversas das quais o usuário **não** era mais participante, agindo como o bot
  confiável (Assistant Talk Bot) — IDOR de escrita sobre a conversa.

Padrão: qualquer endpoint que aceita `message_id`/`roomId`/`conversation_id` e
executa ação (traduzir, resumir, apagar, postar) é candidato.

## 3. Cross-tenant em features de IA

Se a IA tem "espaços", "workspaces", "projetos" ou bases de conhecimento por
tenant, o `tenant_id`/`workspace_id` no input é o eixo. Teste trocar o ID do
tenant mantendo a sessão de A (ver `idor-cross-tenant-e-admin`). Para RAG/vector
store, o análogo é o `namespace`/`collection` do índice (ver `hunt-rag-vector` no
repositório principal).

## 4. Callbacks e jobs assíncronos

Features de IA costumam ser assíncronas: você agenda uma tarefa e o servidor
chama de volta um `callback`/`job_id`/`taskId`. Se o callback aceita um ID de
conversa/objeto sem checar dono, você injeta conteúdo no contexto de outro
(Nextcloud #3799010). Teste trocar o `taskId`/`conversationId` no callback.

## 5. O que o histórico pode conter (impacto)

- PII de outros usuários (nomes, e-mails, dados de suporte);
- **prompts internos** / system prompts;
- dados de negócio (faturas, tickets, credenciais coladas no chat);
- contexto de RAG com documentos privados.

Um histórico exposto pode ser High/Critical mesmo sendo "só" texto.

## Evidência mínima (`record_finding`)

- `endpoint` + operação (`operationName`) + o ID trocado.
- `evidence`: resposta com trecho do histórico de B (redigido) ou confirmação de
  que a conversa de B foi apagada/alterada.
- `control_evidence`: seu ID retornando seu histórico; B legítimo com o mesmo
  histórico.
- `chain` (se houver): conversa de B → PII/segredo → impacto.

## Cobertura (`record_coverage`)

- `leitura-conversa` — query com ID de B retorna histórico?
- `escrita/exclusao` — apagar/alterar conversa de B?
- `callback` — `taskId`/`callback` sem checagem de dono?
- `cross-tenant` — `tenant_id`/`workspace_id` de outro escopo?
- `conteudo-sensivel` — o histórico contém PII/prompt interno?

## Falsos positivos e kill signals

- Conversa retornada é a **sua** (backend usa a sessão, ignora o ID).
- Histórico de B é **compartilhado publicamente** (link de compartilhamento).
- Callback rejeitado por validação de participante (ex.: Nextcloud corrigido em
  3.3.0 limita a participantes ativos).
- Erro de autorização (`data:null`/`errors`) ao usar ID de B.
- Conteúdo "de outro usuário" é, na verdade, dado de demonstração público.

## Orçamento e parada

- Prova mínima: um histórico de B controlado (você cria a conversa de B) visível
  ou apagado por A.
- Não exfiltre históricos reais de terceiros; use conta controlada.
- Se o backend valida participante/tenant, registre `protegido` e passe adiante.
