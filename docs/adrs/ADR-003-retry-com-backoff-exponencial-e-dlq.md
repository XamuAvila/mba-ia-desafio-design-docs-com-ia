# ADR-003: Retry com backoff exponencial e DLQ

**Data:** Reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
**Decisores:** Larissa (Tech Lead, fecha), Diego (propõe), Bruno (questiona), Marcos (aceita); Sofia (ADMIN no replay)
**Fonte:** [09:14]–[09:19], [09:35]–[09:36], [09:42], [09:48]

## Status

Aceita. Retry fechado em [09:17] Larissa ("Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h"); DLQ em tabela separada reafirmada no resumo de [09:48] Larissa, sem objeção em [09:49].

## Contexto

O cliente pode estar offline ([09:14] Larissa). É preciso retentar sem deixar evento pendurado para sempre e sem perder o que falhou de vez. Já houve cliente com indisponibilidade de duas horas em manutenção planejada ([09:16] Diego). O worker trata como falha a chamada que não responder em 10 segundos ([09:42] Diego).

## Decisão

- Backoff exponencial com **5 tentativas e intervalos 1m/5m/30m/2h/12h**; esgotadas, a falha é permanente e o evento vai para a DLQ ([09:15], [09:17] Diego; [09:17] Larissa). Diego estimou "quase 15 horas entre primeira falha e última tentativa".
- Timeout de 10s por chamada; estourou, conta como falha e marca para retry ([09:42] Diego).
- DLQ em tabela separada, `webhook_dead_letter`, com payload, motivo da falha e timestamp: leitura da outbox fica mais limpa e serve de evidência para debug e reprocessamento ([09:18] Diego).
- Replay manual via `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18], [09:35] Diego). Exige role ADMIN (reaproveitando `requireRole`, ver [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md)) e registra em log quem executou ([09:36] Sofia, Larissa).

## Alternativas Consideradas

1. **Retry indefinido com backoff.** Rejeitada: evento pode ficar "pendurado pra sempre se o cliente sumiu" ([09:15] Diego).
2. **Apenas 3 tentativas** ([09:16] Bruno, "mais agressivo"). Rejeitada: seriam três tentativas em 30 minutos e o evento seria dado como morto ("mataria"); "3 é pouco" ([09:16] Diego).
3. **Marcar "failed" na própria outbox, sem tabela separada** (pergunta de [09:17] Larissa). Preterida em favor da tabela `webhook_dead_letter` pela leitura mais limpa da outbox e pela evidência para debug ([09:18] Diego). Sem rejeição formal na transcrição.

## Consequências

### Positivas
- Cobre indisponibilidades longas do cliente, inclusive manutenção de duas horas.
- Falha permanente fica isolada e consultável, com replay auditável.
- Número de tentativas finito: nada fica pendurado indefinidamente.

### Negativas
- Entregas com falha podem chegar até cerca de 15 horas depois; Marcos considerou aceitável ([09:17]).
- Replay é manual: depende de um ADMIN agir.
- Mais uma tabela e mais um endpoint para manter; a entrega at-least-once pode duplicar eventos (ver [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md)).

Trade-off: janela longa de recuperação e DLQ isolada, ao custo de latência alta nas falhas e de operação manual no reprocessamento.

**Em aberto:**
- A contagem não está resolvida: "5 tentativas" com 5 intervalos implica o primeiro envio mais 5 retentativas; com 4 intervalos o primeiro envio conta como tentativa. A reunião não esclareceu.
- O status "falhou" da outbox ([09:08] Diego) coexiste com a DLQ; seu papel exato (falha transitória aguardando retry, por inferência) não foi dito.
- Comportamento ao exceder 64KB (evento vai à DLQ ou erro) e a tabela do histórico de entregas não foram definidos.
- Email ao cliente após falhas fica para próxima fase ([09:37] Larissa); rate limiting de saída é "observar e decidir depois" ([09:39] Larissa).

## Referências

- [09:14] Larissa — cliente offline
- [09:15] Diego — backoff, 5 tentativas, retry indefinido
- [09:16] Bruno — 3 tentativas
- [09:16] Diego — 3 é pouco
- [09:17] Diego — progressão 1m/5m/30m/2h/12h
- [09:17] Marcos — 15 horas aceitável
- [09:17] Larissa — decisão e pergunta sobre DLQ
- [09:18] Diego — `webhook_dead_letter` e replay
- [09:35] Diego — endpoint de replay
- [09:36] Sofia — ADMIN e auditoria
- [09:36] Larissa — decisão ADMIN
- [09:42] Diego — timeout de 10s
- [09:48] Larissa — resumo
- Código: `src/middlewares/auth.middleware.ts` (`requireRole`)
- ADRs relacionados: [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md)
