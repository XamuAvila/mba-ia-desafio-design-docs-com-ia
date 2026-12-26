# Architectural Decision Records

Decisões do sistema de webhooks de notificação de pedidos, um arquivo por decisão, no padrão `ADR-NNN-titulo-da-decisao.md`.

| ADR | Decisão | Status |
|---|---|---|
| [ADR-001](./ADR-001-outbox-no-mysql.md) | Padrão outbox no MySQL | Aceita |
| [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md) | Worker em processo separado com polling | Aceita |
| [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial e DLQ | Aceita |
| [ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint | Aceita |
| [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com X-Event-Id | Aceita |
| [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões do projeto | Aceita |
| [ADR-007](./ADR-007-payload-snapshot-na-insercao.md) | Payload em snapshot na inserção da outbox | Aceita |
