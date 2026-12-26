# FDD — Webhooks de notificação de status de pedidos

Como construir o que o [RFC](./RFC.md) propõe. Problema e escopo de produto: [PRD](./PRD.md). Decisões: [ADRs](./adrs/).

**Convenção:** o que está marcado **(proposto)** não foi definido na reunião; é sugestão a validar na revisão, não decisão.

## Contexto e motivação técnica

`OrderService.changeStatus` (`src/modules/orders/order.service.ts`) roda em uma `prisma.$transaction`: lê o pedido com itens, valida a transição, movimenta estoque, atualiza `orders` e grava `order_status_history`. Não há eventos, filas nem chamadas de saída. Um HTTP dentro dessa transação travaria mudanças de status e não teria como fazer rollback por cliente fora do ar ([09:04] Bruno). Por isso: outbox na transação e entrega fora dela ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)).

## Objetivos técnicos

- **FDD-OBJ-01** — Evento registrado se, e somente se, a mudança de status for confirmada.
- **FDD-OBJ-02** — Entrega abaixo de 10s no caminho sem falhas ([09:02] Marcos), com polling de 2s ([09:10] Larissa).
- **FDD-OBJ-03** — Nenhum I/O externo no processo da API.
- **FDD-OBJ-04** — Zero infraestrutura nova; padrões do projeto ([ADR-006](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md)).

## Escopo e exclusões

**FDD-ESC-01** — Dentro: tabelas e migration; `publishWebhookEvent`; módulo `src/modules/webhooks` (novo, a criar); `src/worker.ts` (novo, a criar); CRUD de configuração, rotação de secret, histórico de entregas e replay de DLQ.

**FDD-ESC-02** — Fora: email ao cliente ([09:37] Larissa); painel visual ([09:40] Larissa); rate limiting de saída ([09:39] Larissa); webhooks de entrada ([09:02] Marcos); arquivamento de linhas entregues após cerca de 30 dias ([09:08] Diego); múltiplos workers ([09:13] Diego); exactly-once ([09:25] Diego).

**FDD-ESC-03** — Evento na criação do pedido (`OrderService.create`, que não passa por `changeStatus`): fora desta especificação **(proposto)**; ver [Pontos em aberto](#pontos-em-aberto).

## Modelo de dados (proposto)

Os campos de configuração vêm de [09:21] Bruno; estados e índices da outbox, de [09:08] Diego (pendente, processando, falhou, entregue); a DLQ, de [09:18] Diego. Os nomes `PENDING`, `PROCESSING`, `FAILED` e `DELIVERED` são **(propostos)**, no padrão dos enums de `prisma/schema.prisma`. Nomes de colunas e a tabela de entregas são **(propostos)**.

**FDD-DADOS-06** — IDs UUID `@db.Char(36)` ([09:51] Larissa) e tabelas com `@@map` em snake_case, como em `prisma/schema.prisma`.

| Tabela | Campos |
|---|---|
| **FDD-DADOS-01** — `webhooks` | id, customerId, url, secret, previousSecret, previousSecretExpiresAt, statuses (JSON de `OrderStatus`), active, createdAt, updatedAt. Índice em customerId |
| **FDD-DADOS-02** — `webhook_outbox` | id, eventId, webhookId, orderId, payload (JSON), status (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED`), attempts, nextAttemptAt, createdAt. Índices em status e createdAt |
| **FDD-DADOS-03** — `webhook_dead_letter` | id, eventId, webhookId, orderId, payload, failureReason, failedAt |
| **FDD-DADOS-04** — `webhook_deliveries` **(proposta)** | id, eventId, webhookId, attempt, success, responseStatus, responseBody, durationMs, payload, createdAt |

**FDD-DADOS-05** — A secret precisa ser recuperável para assinar, portanto não pode ser guardada como hash. Cifragem em repouso não foi discutida.

## Fluxos detalhados

### **FDD-FLUXO-01** — Criação do evento na outbox

Nome e parâmetros propostos em [09:41] Bruno; os tipos são **(propostos)**. Recebe o `tx`, sem injetar repositório no `OrderService`:

```ts
publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Order,            // lido antes do update (proposto)
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void>
```

1. `changeStatus` chama a função dentro da própria transação ([09:40] Bruno), depois de `tx.orderStatusHistory.create` **(posição proposta)**.
2. Busca os webhooks ativos de `order.customerId` cujo `statuses` contém `toStatus`. Nenhum: retorna sem inserir ([09:34] Bruno).
3. Gera um `eventId` (UUID) e renderiza o payload (snapshot, [ADR-007](./adrs/ADR-007-payload-snapshot-na-insercao.md)).
4. Se o JSON passar de 64KB, é erro; nunca truncar ([09:24] Larissa). O efeito (abortar a transação ou registrar só a falha) está em aberto (RFC-QA-05).
5. Insere uma linha `PENDING` por webhook, todas com o mesmo `eventId` **(proposto)**; ver RFC-QA-04.
6. Qualquer falha na inserção propaga e desfaz a transação inteira ([09:40] Bruno).

### **FDD-FLUXO-02** — Processamento pelo worker

1. `src/worker.ts` (novo, a criar) sobe com PrismaClient próprio ([09:30] Bruno) e executa o loop do processador, em `src/modules/webhooks` (novo, a criar) (nome do arquivo em aberto, [09:28] Bruno).
2. A cada 2s, lê um lote pequeno ([09:08] Diego) de `PENDING` com `nextAttemptAt` vencido, por `createdAt` crescente. Tamanho do lote: a definir. O próximo ciclo só é agendado após o término do atual **(proposto)**.
3. Marca `PROCESSING`; carrega URL e secret do webhook.
4. Assina o corpo e envia ([FDD-CONTRATO-08](#fdd-contrato-08--requisição-de-saída-para-o-cliente)). A chamada ocorre fora de qualquer transação de banco **(proposto)**.
5. Registra a tentativa no histórico (sucesso ou falha, resposta, duração).
6. Sucesso, ou seja, resposta 2xx **(proposto)**: `DELIVERED`. Caso contrário: FDD-FLUXO-03.

Um único worker: a ordem segue `createdAt` apenas enquanto não há retry (RFC-QA-02).

### **FDD-FLUXO-03** — Retry

```ts
const BACKOFF = ['1m', '5m', '30m', '2h', '12h'];  // [09:17] Diego
// MAX_ENVIOS = 5 ou 6: a definir (RFC-QA-01)
onFailure(row):
  row.attempts += 1
  delay = BACKOFF[row.attempts - 1]
  if (row.attempts >= MAX_ENVIOS || !delay) -> FDD-FLUXO-04
  else status = 'PENDING'; nextAttemptAt = now + delay
```

O valor de `MAX_ENVIOS` depende da questão em aberto [RFC-QA-01](./RFC.md#questões-em-aberto).

A linha volta a `PENDING` **(proposto)**, pois o worker lê só pendentes ([09:08] Diego). O uso do estado `FAILED` (o "falhou" da mesma fala) não foi definido, e o [ADR-003](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) deixa o ponto em aberto; se ele marcar a linha que aguarda retry, o worker terá de ler também esse estado.

### **FDD-FLUXO-04** — Envio à DLQ

Numa única transação **(proposto)**: inserir em `webhook_dead_letter` payload, motivo da falha e horário ([09:18] Diego) e remover a linha da outbox ("move pra DLQ", [09:15] Diego).

### **FDD-FLUXO-05** — Replay manual

1. ADMIN chama FDD-CONTRATO-07.
2. Numa transação, o evento volta à outbox como `PENDING` ([09:18] Diego), com `attempts = 0` e o mesmo `eventId` e payload **(proposto)**.
3. A linha da DLQ é mantida como evidência **(proposto)**.
4. Log com o `userId` de quem executou ([09:36] Sofia).

### **FDD-FLUXO-06** — Rotação de secret

A nova secret substitui a atual; a antiga vai para `previousSecret` com expiração em 24h ([09:21] Sofia). Como assinar nesse intervalo está em aberto (RFC-QA-03). Assinar só com a nova anularia o objetivo da convivência; restam enviar duas assinaturas ou manter a antiga até expirar.

## Contratos públicos

Base `/api/v1` (`src/app.ts`). Todos exigem `Authorization: Bearer <JWT>`. A API usa camelCase; o payload de saída usa os nomes ditos na reunião, em snake_case. Valores dos exemplos são ilustrativos. Só dois caminhos foram ditos na reunião (CONTRATO-06 e 07); os demais são **(propostos, path não definido na reunião)**.

Erros seguem o formato de `src/middlewares/error.middleware.ts`:

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

Comuns a todos: 401 `UNAUTHORIZED`, 400 `VALIDATION_ERROR` (schema Zod), 500 `INTERNAL_SERVER_ERROR`.

### **FDD-CONTRATO-01** — Cadastrar webhook

`POST /api/v1/webhooks` **(proposto)**. `customerId` vai no body, nunca no JWT ([09:32] Larissa). A secret é gerada pela plataforma e devolvida na criação ([09:31] Marcos). Status: 201, 400, 401, 404 (cliente inexistente; sai como `NOT_FOUND`, de `NotFoundError('Customer')`, e não como `WEBHOOK_*`).

Request:

```http
POST /api/v1/webhooks HTTP/1.1
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "customerId": "6f1c2a9e-3b7d-4c21-9a55-0d8e1f2a3b4c",
  "url": "https://cliente.example.com/webhooks/pedidos",
  "statuses": [
    "SHIPPED",
    "DELIVERED"
  ]
}
```

Response:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "b2a7e0c4-58d1-4f0e-8c3b-7a9d2e1f6c05",
  "customerId": "6f1c2a9e-3b7d-4c21-9a55-0d8e1f2a3b4c",
  "url": "https://cliente.example.com/webhooks/pedidos",
  "statuses": [
    "SHIPPED",
    "DELIVERED"
  ],
  "active": true,
  "secret": "<gerada pela plataforma>"
}
```

### **FDD-CONTRATO-02** — Listar webhooks de um cliente

`GET /api/v1/customers/:customerId/webhooks` **(proposto)**. Paginação no formato de `src/shared/http/response.ts`. A secret não é devolvida **(proposto)**. Status: 200, 400, 401, 404 (cliente inexistente, `NOT_FOUND`) **(proposto)**.

Request:

```http
GET /api/v1/customers/6f1c2a9e-3b7d-4c21-9a55-0d8e1f2a3b4c/webhooks?page=1&pageSize=20 HTTP/1.1
Authorization: Bearer <jwt>
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "id": "b2a7e0c4-58d1-4f0e-8c3b-7a9d2e1f6c05",
      "url": "https://cliente.example.com/webhooks/pedidos",
      "statuses": [
        "SHIPPED",
        "DELIVERED"
      ],
      "active": true
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

### **FDD-CONTRATO-03** — Editar webhook

`PATCH /api/v1/webhooks/:id` **(proposto)**. Campos opcionais: `url`, `statuses`, `active`. `statuses` vale para eventos futuros (o filtro é na inserção); `url` é lida no envio e alcança também os pendentes **(proposto)**. O payload enfileirado não muda. Status: 200, 400, 401, 404.

Request:

```http
PATCH /api/v1/webhooks/b2a7e0c4-58d1-4f0e-8c3b-7a9d2e1f6c05 HTTP/1.1
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "statuses": [
    "PAID",
    "SHIPPED"
  ],
  "active": true
}
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "b2a7e0c4-58d1-4f0e-8c3b-7a9d2e1f6c05",
  "url": "https://cliente.example.com/webhooks/pedidos",
  "statuses": [
    "PAID",
    "SHIPPED"
  ],
  "active": true
}
```

### **FDD-CONTRATO-04** — Remover webhook

`DELETE /api/v1/webhooks/:id` **(proposto)**. Sem body. Status: 204, 401, 404. Destino dos eventos pendentes e do histórico: em aberto.

Request:

```http
DELETE /api/v1/webhooks/b2a7e0c4-58d1-4f0e-8c3b-7a9d2e1f6c05 HTTP/1.1
Authorization: Bearer <jwt>
```

Response:

```http
HTTP/1.1 204 No Content
```

### **FDD-CONTRATO-05** — Rotacionar secret

`POST /api/v1/webhooks/:id/rotate-secret` **(proposto)**. A antiga vale por mais 24h ([09:21] Sofia). Status: 200, 401, 404.

Request:

```http
POST /api/v1/webhooks/b2a7e0c4-58d1-4f0e-8c3b-7a9d2e1f6c05/rotate-secret HTTP/1.1
Authorization: Bearer <jwt>
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "secret": "<nova secret>",
  "previousSecretExpiresAt": "2026-01-16T12:00:00.000Z"
}
```

### **FDD-CONTRATO-06** — Histórico de entregas

`GET /api/v1/webhooks/:id/deliveries` ([09:34] Marcos). Últimas 100 entregas, da mais recente para a mais antiga **(ordem proposta)**, com sucesso/falha, payload, resposta e tempo de resposta. Se 100 é limite fixo ou página, está em aberto. Status: 200, 401, 404.

Request:

```http
GET /api/v1/webhooks/b2a7e0c4-58d1-4f0e-8c3b-7a9d2e1f6c05/deliveries HTTP/1.1
Authorization: Bearer <jwt>
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "eventId": "0d9c4f7a-1e2b-4a88-b6d3-5c7e9f012a34",
      "success": false,
      "attempt": 1,
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "durationMs": 842,
      "payload": {
        "event_type": "order.status_changed",
        "to_status": "SHIPPED"
      },
      "createdAt": "2026-01-15T12:00:02.000Z"
    }
  ]
}
```

### **FDD-CONTRATO-07** — Replay de dead letter

`POST /api/v1/admin/webhooks/dead-letter/:id/replay` ([09:18] Diego). `requireRole('ADMIN')` ([09:36] Larissa). Status: 202 **(proposto)**, 401, 403, 404.

Request:

```http
POST /api/v1/admin/webhooks/dead-letter/4b8d2f61-9c0a-4e57-b3a2-1d6e8f90a7c5/replay HTTP/1.1
Authorization: Bearer <jwt>
```

Response:

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{
  "eventId": "0d9c4f7a-1e2b-4a88-b6d3-5c7e9f012a34",
  "status": "PENDING"
}
```

### **FDD-CONTRATO-08** — Requisição de saída para o cliente

`POST <url do webhook>` (método **proposto**), somente https. Timeout de 10s ([09:42] Diego). Payload de [09:43] Diego e headers de [09:44] Diego; `X-Webhook-Id` de [09:44] Sofia. Sem `items`: detalhes via `GET /api/v1/orders/:id`.

| Header | Valor |
|---|---|
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento; o mesmo em todas as tentativas; chave de deduplicação (com mais de um endpoint por cliente, ver RFC-QA-04) |
| `X-Signature` | HMAC-SHA256 do corpo exato enviado, com a secret do endpoint (hex **proposto**) |
| `X-Timestamp` | momento do envio, para o cliente detectar replay (ISO 8601 **proposto**) |
| `X-Webhook-Id` | id do cadastro de webhook |

Request:

```http
POST https://cliente.example.com/webhooks/pedidos HTTP/1.1
Content-Type: application/json
X-Event-Id: 0d9c4f7a-1e2b-4a88-b6d3-5c7e9f012a34
X-Signature: <HMAC-SHA256 do corpo>
X-Timestamp: 2026-01-15T12:00:02.000Z
X-Webhook-Id: b2a7e0c4-58d1-4f0e-8c3b-7a9d2e1f6c05

{
  "event_id": "0d9c4f7a-1e2b-4a88-b6d3-5c7e9f012a34",
  "event_type": "order.status_changed",
  "timestamp": "2026-01-15T12:00:00.000Z",
  "order_id": "9a3e5d10-7c42-4b9f-a1e8-2f6b0c4d8e71",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2a9e-3b7d-4c21-9a55-0d8e1f2a3b4c",
  "total_cents": 15990
}
```

Response (do cliente):

```http
HTTP/1.1 204 No Content
```

O `204` é um exemplo: qualquer 2xx conta como sucesso **(proposto)** e o corpo é livre.

`timestamp` é o momento do evento **(proposto)**; `X-Timestamp`, o do envio ([09:44] Diego). A assinatura cobre o corpo ([09:22] Sofia), portanto não protege o `X-Timestamp`.

## Matriz de erros previstos

Os três primeiros códigos foram citados em [09:28] Bruno; os demais são **(propostos)**, seguindo o prefixo `WEBHOOK_` de [09:29] Larissa. Classes novas estendem as de `src/shared/errors`.

| ID | Código | HTTP | Classe base | Quando |
|---|---|---|---|---|
| **FDD-ERR-01** | `WEBHOOK_NOT_FOUND` | 404 | `AppError` (`NotFoundError` tem código fixo) | webhook inexistente |
| **FDD-ERR-02** | `WEBHOOK_INVALID_URL` | 400 | `BadRequestError` | URL inválida ou não https ([09:23] Sofia) |
| **FDD-ERR-03** | `WEBHOOK_SECRET_REQUIRED` | interno (a definir) | motivo de falha | código citado em [09:28] Bruno; gatilho não definido na reunião |
| **FDD-ERR-04** | `WEBHOOK_PAYLOAD_TOO_LARGE` **(proposto)** | 422 **(proposto)** | `UnprocessableEntityError` | payload acima de 64KB; se chega à API depende de RFC-QA-05 |
| **FDD-ERR-05** | `WEBHOOK_DEAD_LETTER_NOT_FOUND` **(proposto)** | 404 | `AppError` | replay de id inexistente |
| **FDD-ERR-06** | `WEBHOOK_DELIVERY_TIMEOUT` **(proposto)** | interno | motivo de falha | sem resposta em 10s |
| **FDD-ERR-07** | `WEBHOOK_DELIVERY_FAILED` **(proposto)** | interno | motivo de falha | erro de rede ou resposta não 2xx **(proposto)** |

**FDD-VAL-01** — URL e Zod: o middleware `validate` converte qualquer erro de schema em `VALIDATION_ERROR`. Para atender às duas falas (regra no Zod, código `WEBHOOK_INVALID_URL`), **(proposto)**: o schema da rota aceita string e o service aplica `z.string().url().startsWith('https://')`, lançando FDD-ERR-02.

## Estratégias de resiliência

- **FDD-RES-01** — Timeout de 10s por chamada; estouro é falha com retry ([09:42] Diego). Implementação com `AbortSignal.timeout` **(proposto)**.
- **FDD-RES-02** — Backoff 1m/5m/30m/2h/12h ([09:17] Larissa). Persistir o próximo envio em `nextAttemptAt`, para o agendamento sobreviver a reinício do worker **(proposto)**.
- **FDD-RES-03** — Fallback: DLQ com replay manual. Não há canal alternativo (email adiado); o cliente ainda pode consultar `GET /api/v1/orders/:id`.
- **FDD-RES-04** — Isolamento: worker em processo separado; reiniciar a API não o derruba ([09:11] Diego).
- **FDD-RES-05** — Encerramento em SIGINT/SIGTERM como em `src/server.ts`: parar de buscar, concluir o envio em curso, desconectar o Prisma **(proposto)**.

## Observabilidade

A reunião só definiu o uso do Pino ([09:29] Bruno) e o log do replay. O restante é **proposto**.

- **FDD-OBS-01** — Logs estruturados com `eventId`, `webhookId`, `orderId`, `attempt`, `durationMs`: `webhook_delivery_succeeded`, `webhook_delivery_failed`, `webhook_moved_to_dlq`, `webhook_dlq_replayed` (com `userId`), `webhook_secret_rotated`, `worker_started`. O `errorMiddleware` não loga `AppError`.
- **FDD-OBS-02** — Métricas **(proposto; métricas não discutidas na reunião)**: pendentes na outbox; idade do pendente mais antigo; entregas por resultado; duração do envio; latência mudança→entrega (meta <10s); itens na DLQ. O projeto não tem biblioteca de métricas: começar por logs e consultas SQL; ferramenta a definir.
- **FDD-OBS-03** — Tracing: não existe hoje; há só `X-Request-Id` em `src/middlewares/request-logger.middleware.ts`, restrito ao HTTP de entrada. Mínimo **(proposto)**: correlacionar API, worker e cliente pelo `eventId`. Tracing distribuído não foi discutido.
- **FDD-OBS-04** — Acrescentar `*.secret`, `*.previousSecret` e `*.signature` à redação do logger **(proposto)**; há precedente de cliente que vazou secret em log ([09:22] Diego).

## Dependências e compatibilidade

- **FDD-DEP-01** — Nenhuma dependência nova: `fetch` (Node >=20) e `node:crypto` são nativos; Prisma, Zod, Pino, Express e `uuid` já estão em `package.json`.
- **FDD-DEP-02** — Nova migration Prisma; não editar `prisma/migrations/20260519182739_init/migration.sql`.
- **FDD-DEP-03** — Contratos existentes não mudam. `PATCH /api/v1/orders/:id/status` passa a poder falhar se a gravação na outbox falhar.
- **FDD-DEP-04** — `orderId` na outbox, DLQ e histórico sem chave estrangeira **(proposto)**, para não quebrar `DELETE /api/v1/orders/:id` de pedido `CANCELLED`.
- **FDD-DEP-05** — Uma FK de `webhooks` para `customers` faria a remoção de cliente com webhook falhar; `errorMiddleware` não trata esse erro do Prisma (P2003) e responderia 500. Definir `onDelete` na migration.
- **FDD-DEP-06** — Implantação precisa de um segundo processo (`npm run worker`), com a mesma `DATABASE_URL`.
- **FDD-DEP-07** — Revisão de segurança de HMAC e geração de secret antes do deploy, mínimo de dois dias úteis ([09:46] Sofia).

## Critérios de aceite técnicos

- [ ] **FDD-CA-01** — Mudança de status com webhook interessado cria linha na outbox; rollback não deixa linha.
- [ ] **FDD-CA-02** — Status não assinado não cria linha.
- [ ] **FDD-CA-03** — Payload reflete o estado da mudança mesmo após o pedido mudar.
- [ ] **FDD-CA-04** — `X-Signature` é verificável com a secret devolvida no cadastro; `http://` é recusado.
- [ ] **FDD-CA-05** — Sem resposta em 10s vira falha; atrasos seguem 1m/5m/30m/2h/12h, contagem conforme RFC-QA-01 (teste com relógio controlado).
- [ ] **FDD-CA-06** — Esgotadas as tentativas, o evento está na DLQ e fora da outbox **(proposto**: a remoção da outbox, ver FDD-FLUXO-04).
- [ ] **FDD-CA-07** — Replay: 403 para OPERATOR; para ADMIN, recoloca como `PENDING` e registra o usuário.
- [ ] **FDD-CA-08** — Após rotação, o cliente com a secret antiga ainda valida por 24h.
- [ ] **FDD-CA-09** — Reiniciar a API não interrompe entregas.
- [ ] **FDD-CA-10** — Nenhuma secret aparece em log **(proposto**; motivação: [09:22] Diego).

## Integração com o sistema existente

- **FDD-INT-01** — `src/modules/orders/order.service.ts`: em `changeStatus`, chamar `publishWebhookEvent(tx, order, from, to)` dentro da mesma transação ([09:40] Bruno), logo após `tx.orderStatusHistory.create` e antes da releitura do pedido **(posição proposta)**. O construtor não muda.
- **FDD-INT-02** — `src/shared/errors/app-error.ts`: base (`statusCode`, `errorCode`, `details`) das classes `WebhookNotFoundError` (nova, a criar) e afins.
- **FDD-INT-03** — `src/shared/errors/http-errors.ts`: `BadRequestError` e `UnprocessableEntityError` aceitam código próprio; `NotFoundError` não.
- **FDD-INT-04** — `src/middlewares/error.middleware.ts`: nenhuma alteração; já serializa qualquer `AppError` ([09:29] Bruno).
- **FDD-INT-05** — `src/middlewares/auth.middleware.ts`: `authenticate` em todas as rotas; `requireRole('ADMIN')` no replay. Roles existentes: `ADMIN` e `OPERATOR`.
- **FDD-INT-06** — `src/routes/index.ts`: incluir `webhooks` em `Controllers` e montar `/webhooks`, `/customers/:customerId/webhooks` (router com `mergeParams`) e `/admin/webhooks` **(montagem proposta)**; a composição entra em `buildControllers` (`src/app.ts`).
- **FDD-INT-07** — `prisma/schema.prisma`: novos models e a relação em `Customer`.
- **FDD-INT-08** — `package.json`: script `worker` ([09:11] Larissa), no padrão de `start`: `node --env-file=.env dist/worker.js` (novo, a criar) **(proposto)**.
- **FDD-INT-09** — `src/server.ts`: modelo para `src/worker.ts` (novo, a criar) (bootstrap, shutdown); o worker não chama `listen` e obtém o cliente via `src/config/database.ts` **(proposto)**.
- **FDD-INT-10** — `src/shared/logger/index.ts`: reutilizar o `logger`; ampliar a lista `redact`, que hoje tem `req.headers.authorization`, `req.headers.cookie`, `*.password`, `*.passwordHash`, `*.token` e `*.accessToken` e não cobre secret nem assinatura.
- **FDD-INT-11** — `tests/setup.ts`: incluir as novas tabelas na limpeza, antes de `customer`. Os testes seguem o padrão atual (Vitest e Supertest contra MySQL real, em `tests/`); `tests/orders.test.ts` deve continuar passando. Ponta a ponta ([09:46] Larissa): um receptor de teste valida assinatura e headers e simula lentidão, erro e indisponibilidade **(proposto)**.

## Riscos e mitigação

- **FDD-RISK-01** — Envio em série: um endpoint a 10s de timeout atrasa toda a fila. Mitigação: métrica de idade do pendente; avaliar concorrência entre pedidos distintos.
- **FDD-RISK-02** — Worker morre com linhas em `PROCESSING`, que ninguém relê. Mitigação **(proposta)**: no boot do worker único, devolver `PROCESSING` a `PENDING`; o reenvio é coberto pelo at-least-once (RFC-QA-08).
- **FDD-RISK-03** — Secrets legíveis no banco e em respostas de criação/rotação. Mitigação: redação de logs, não devolvê-las em consultas e decidir cifragem na revisão de Sofia.
- **FDD-RISK-04** — Outbox, DLQ e histórico crescem sem arquivamento. Mitigação: índices ([09:08] Diego) e acompanhar o volume; arquivamento é trabalho posterior.
- **FDD-RISK-05** — Transação de `changeStatus` mais longa. Mitigação: só uma consulta indexada por `customerId` e inserts; nenhum I/O externo.

## Pontos em aberto

Questões de arquitetura: RFC-QA-01 a 11, no [RFC](./RFC.md#questões-em-aberto). Específicas de implementação:

- **FDD-QA-01** — O replay preserva o `event_id`? (proposta em FDD-FLUXO-05)
- **FDD-QA-02** — Só 2xx é sucesso? Codificação de `X-Signature` e formato de `X-Timestamp`?
- **FDD-QA-03** — Eventos pendentes de webhook removido ou desativado: descartar, entregar ou mandar à DLQ?
- **FDD-QA-04** — Criação do pedido (`OrderService.create`) deve gerar evento?
- **FDD-QA-05** — Papel do estado `FAILED` (ver FDD-FLUXO-03).
- **FDD-QA-06** — Nome do arquivo do processador: `webhook.worker.ts` ou `webhook.processor.ts` (novo, a criar) ([09:28] Bruno).
- **FDD-QA-07** — Tamanho do lote; configuração de polling e timeout (`src/config/env.ts` não tem variáveis para isso).
- **FDD-QA-08** — Onde persistir o histórico e por quanto tempo; 100 fixos ou paginados.
- **FDD-QA-09** — Rotação repetida dentro das 24h.
