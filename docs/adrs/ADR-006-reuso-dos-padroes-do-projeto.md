# ADR-006: Reuso dos padrões do projeto

**Data:** Reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
**Decisores:** Larissa (Tech Lead, fecha em [09:30]), Bruno (propõe estrutura, erros e hook); Diego concorda; Sofia (ADMIN no replay)
**Fonte:** [09:27]–[09:30], [09:36], [09:40]–[09:41], [09:48]

## Status

Aceita. Fechada em [09:30] Larissa: "Decisão: reuso máximo do que já existe".

## Contexto

O código já tem um padrão claro: cada domínio é um módulo em `src/modules` com controller, service, repository, routes e schemas ([09:27] Bruno). Não há hoje nenhuma ocorrência de webhook, outbox ou worker no código. A alteração crítica fica em `OrderService.changeStatus` ([09:40] Bruno).

## Decisão

Webhook segue os padrões existentes, sem tecnologia nova ([09:29] Bruno):

- **Módulo** `src/modules/webhooks` (novo, a criar) com controller, service, repository, routes e schemas, igual a `src/modules/orders/*` (`order.controller.ts`, `order.service.ts`, `order.repository.ts`, `order.routes.ts`, `order.schemas.ts`). A lógica do worker fica em arquivo do módulo; o entry-point é `src/worker.ts` (novo, a criar) ([09:28] Bruno; ver [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md)). Rotas novas entram em `src/routes/index.ts`; a composição manual fica em `src/app.ts` (`buildControllers`).
- **Erros:** `AppError` (`src/shared/errors/app-error.ts`, com `statusCode`, `errorCode`, `details`) e as subclasses de `src/shared/errors/http-errors.ts`, com códigos próprios no prefixo `WEBHOOK_` (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`, "etc.") ([09:28] Bruno; [09:29] Larissa). A lista completa não foi definida.
- **Middleware de erro:** `src/middlewares/error.middleware.ts` já trata `AppError`, Zod e Prisma; "vai pegar nossos erros sem precisar mudar nada" ([09:29] Bruno).
- **Validação:** schemas Zod e o middleware `validate` (`src/middlewares/validate.middleware.ts`). Há um conflito a resolver: a reunião pôs a exigência de https no schema Zod ([09:23] Sofia) e também citou o código `WEBHOOK_INVALID_URL` ([09:28] Bruno), mas o middleware atual devolve todo erro de schema como `VALIDATION_ERROR`. A solução proposta está na [matriz de erros do FDD](../FDD.md#matriz-de-erros-previstos).
- **Logger:** Pino via `src/shared/logger/index.ts`, nada novo ([09:29] Bruno).
- **Autorização:** `authenticate` e `requireRole` de `src/middlewares/auth.middleware.ts`. O replay de DLQ exige role ADMIN com `requireRole` ([09:36] Larissa); o restante do CRUD aceita qualquer role autenticada, "por enquanto" ([09:37] Sofia).
- **Hook em `changeStatus`:** função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `tx` da transação atual, chamada por `order.service.ts` ([09:41] Bruno); "função pura recebendo o tx" ([09:41] Diego).

## Alternativas Consideradas

1. **Injetar o repository inteiro do webhook no `OrderService`** ([09:41] Bruno levanta). Rejeitada: "Não precisa injetar repository inteiro" ([09:41] Diego). A função `publishWebhookEvent(tx, ...)` basta e usa o `tx` já aberto.
2. **Criar mecanismos próprios (erros, logger, módulo fora do padrão)** (plausível; não discutida). Descartada de fato pela decisão de "reuso máximo" ([09:30] Larissa).

## Consequências

### Positivas
- Curva de aprendizado mínima: quem conhece `orders` navega em `webhooks`.
- O error middleware e o logger funcionam sem alteração; respostas de erro seguem o formato existente.
- `OrderService` não ganha dependência nova no construtor (hoje `OrderRepository` e `PrismaClient`).

### Negativas
- `NotFoundError` e `ValidationError` têm código fixo (`NOT_FOUND`, `VALIDATION_ERROR`): `WEBHOOK_NOT_FOUND` exige uma subclasse nova de `AppError`; `WEBHOOK_INVALID_URL` pode usar `BadRequestError(message, 'WEBHOOK_INVALID_URL')` (400).
- O logger atual não redige secrets de webhook (ver [FDD-OBS-04](../FDD.md#observabilidade)).
- `changeStatus` passa a depender de `publishWebhookEvent` e de uma tabela nova; os testes existentes rodam contra MySQL real e a limpeza em `tests/setup.ts` precisará incluir as novas tabelas.

Trade-off: consistência e menor risco de implementação em troca de ficar preso aos limites dos padrões atuais (códigos fixos, roles só `ADMIN|OPERATOR`, logger sem redação de secret).

**Em aberto:** [RFC-QA-07](../RFC.md#questões-em-aberto) e [RFC-QA-10](../RFC.md#questões-em-aberto); evento na criação do pedido no [FDD](../FDD.md#pontos-em-aberto).

## Referências

- [09:27] Bruno — estrutura de módulos
- [09:28] Bruno — worker e padrão de erros
- [09:29] Larissa — prefixo `WEBHOOK_`
- [09:29] Bruno — Pino e error middleware
- [09:30] Larissa — decisão de reuso
- [09:36] Larissa — `requireRole`
- [09:37] Sofia — CRUD para qualquer role
- [09:40] Bruno — alteração em `changeStatus`
- [09:41] Bruno — `publishWebhookEvent`
- [09:41] Diego — sem injetar repository
- Código: `src/modules/orders/order.service.ts`, `src/modules/orders/order.controller.ts`, `src/modules/orders/order.repository.ts`, `src/modules/orders/order.routes.ts`, `src/modules/orders/order.schemas.ts`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/logger/index.ts`, `src/routes/index.ts`, `src/app.ts`, `tests/setup.ts`
- ADRs relacionados: [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md), [ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md), [ADR-007](./ADR-007-payload-snapshot-na-insercao.md)
