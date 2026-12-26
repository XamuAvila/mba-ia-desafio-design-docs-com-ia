# ADR-002: Worker em processo separado com polling

**Data:** Reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
**Decisores:** Larissa (Tech Lead, fecha o polling e anota o processo separado), Diego (propõe), Marcos (aceita os 2s); Bruno concorda com a estrutura
**Fonte:** [09:08]–[09:13], [09:30]

## Status

Aceita. Polling fechado em [09:10] Larissa ("Worker em polling, 2s... Aceitamos"); processo separado anotado em [09:12] Larissa.

## Contexto

Os eventos ficam na `webhook_outbox` ([ADR-001](./ADR-001-outbox-no-mysql.md)) e alguém precisa lê-los e chamar o HTTP do cliente. O critério do cliente é "abaixo de 10 segundos" ([09:02] Marcos). O MySQL não tem listener nativo como o NOTIFY/LISTEN do Postgres ([09:09] Diego).

No código, a única entry-point é `src/server.ts` (`bootstrap()`: `buildApp({ prisma })`, `listen`, shutdown em SIGINT/SIGTERM com `prisma.$disconnect()`). `src/config/database.ts` instancia o `prisma` no import. O `package.json` não tem script `worker`; `src/worker.ts` não existe.

## Decisão

- O worker faz polling em loop a cada 2 segundos: busca os eventos pendentes mais antigos, processa e marca ([09:09] Diego). Latência de 2s no pior caso, aceita ([09:10] Larissa).
- O worker roda como processo separado da API: nova entry-point `src/worker.ts` (a criar) e script `npm run worker` ([09:11] Larissa). Mesmo banco e mesma stack, mas fora do processo da API ([09:11] Diego).
- PrismaClient próprio no worker: "PrismaClient é por processo", mesma `DATABASE_URL` ([09:30] Bruno).
- A lógica de processamento fica no módulo, num arquivo tipo `webhook.worker.ts` ou `webhook.processor.ts` ([09:28] Bruno).
- Single-worker: a ordem de entrega segue o `created_at` da outbox, o que dá ordering implícita por `order_id`. Limitação conhecida: sem garantia global e sem garantia se houver múltiplos workers ([09:12] Diego; [09:13] Larissa).

## Alternativas Consideradas

1. **Trigger de banco / listener estilo NOTIFY/LISTEN** ([09:09] Bruno). Rejeitada: a trigger só executa SQL e não notifica processo externo; avisar o worker exigiria improvisar (escrever em arquivo, bater num endpoint), "fica esquisito". Polling de 2s já atende o requisito ([09:09] Diego).
2. **Worker dentro da mesma instância da API.** Rejeitada: "se a API reinicia, perde o worker" ([09:11] Diego).

## Consequências

### Positivas
- Reinício da API não derruba o worker.
- Implementação simples; reutiliza banco, stack e padrões do projeto.
- 2s de polling cabe com folga no critério de 10s.

### Negativas
- Latência mínima de até 2s mesmo sem carga.
- Ordering só por `order_id` e só enquanto houver um único worker; escalar exige particionar por `order_id` ou lock pessimista, "problema do futuro" ([09:13] Diego).
- Mesmo com um único worker, o retry pode quebrar a ordem por `order_id`: um evento em backoff ([09:17] Larissa) pode ser ultrapassado por um posterior do mesmo pedido, pois a ordem assumida é a do `created_at` ([09:12] Diego); em aberto em [RFC-QA-02](../RFC.md#questões-em-aberto).
- Mais um processo para operar e dois pools de conexão ao mesmo banco.

Trade-off: troca-se reatividade imediata por simplicidade e isolamento de falha, aceitando até 2s de atraso e a perda da garantia de ordem ao escalar.

**Em aberto (não discutido):** tamanho do batch ("pequeno"); recuperação de linhas em "processando" se o worker cair; nome final do arquivo do processor; como o polling 2s e o timeout de 10s do HTTP ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)) serão configurados (`src/config/env.ts` não tem variáveis de webhook/worker).

## Referências

- [09:02] Marcos — "abaixo de 10 segundos"
- [09:09] Diego — polling de 2s e por que não trigger
- [09:09] Bruno — pergunta sobre trigger
- [09:10] Larissa — decisão do polling
- [09:10] Marcos — "2 segundos serve"
- [09:11] Diego — processo separado
- [09:11] Larissa — `src/worker.ts` e `npm run worker`
- [09:12] Diego — ordering com single-worker
- [09:13] Larissa — limitação conhecida
- [09:28] Bruno — arquivo do processor
- [09:30] Bruno — PrismaClient separado
- Código: `src/server.ts`, `src/config/database.ts`, `src/config/env.ts`, `package.json`
- ADRs relacionados: [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md)
