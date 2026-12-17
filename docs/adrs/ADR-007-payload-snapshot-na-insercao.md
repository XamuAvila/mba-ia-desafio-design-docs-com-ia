# ADR-007: Payload em snapshot na inserção da outbox

**Data:** Reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
**Decisores:** Larissa (Tech Lead, prefere o snapshot), Diego (concorda), Bruno (levanta a dúvida e fecha: "Decidido")
**Fonte:** [09:43]–[09:44], [09:51]–[09:52]

## Status

Aceita. Fechada em [09:52] Bruno: "Beleza, snapshot. Decidido." Decisão tomada depois do resumo de [09:48] Larissa, já com Marcos e Sofia fora da call (saídas registradas às 09:50).

## Contexto

Bruno perguntou se o evento da outbox guarda o payload já renderizado ou só o `order_id`, renderizando na hora do envio ([09:51] Bruno). Com retry de até cerca de 15 horas ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)), o pedido pode mudar entre a inserção e o envio. No código, `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) já carrega o pedido com itens dentro da transação, de onde saem `customerId`, `orderNumber`, `totalCents`, o status anterior e o novo.

## Decisão

Renderizar o payload na hora da inserção e guardá-lo na `webhook_outbox` ([09:52] Larissa): "Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou". O snapshot é gravado dentro da mesma transação de `changeStatus`, via `publishWebhookEvent(tx, order, fromStatus, toStatus)` ([ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md), [ADR-001](./ADR-001-outbox-no-mysql.md)).

Conteúdo, conforme [09:43] Diego: JSON com `event_id`, `event_type` (ex.: "order.status_changed"), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos da order (ex.: `total_cents`). Sem `items`, para não inflar; o cliente consulta `GET /orders/:id` se quiser detalhes.

## Alternativas Consideradas

1. **Guardar só o `order_id` e renderizar no envio** ([09:51] Bruno). Rejeitada: o evento passaria a refletir o estado atual e não o do momento da mudança: "Senão tem caso esquisito" ([09:52] Larissa).

## Consequências

### Positivas
- O evento descreve o que aconteceu na mudança de status, independente de edições posteriores do pedido.
- O mesmo payload serve a todas as tentativas e ao replay da DLQ, que guarda o payload ([09:18] Diego).
- O worker não precisa consultar `orders` no envio.

### Negativas
- A linha da outbox passa a guardar o JSON completo; ocupa mais espaço do que guardar só o id (inferência a partir da decisão).
- O que foi gravado não se corrige: o cliente que quiser o estado atual precisa chamar `GET /orders/:id`.
- O snapshot é montado dentro da transação de `changeStatus`, que já é descrita como pesada ([09:04] Bruno).

Trade-off: fidelidade ao momento da mudança e worker simples, em troca de mais dado por linha na outbox e de dados potencialmente desatualizados no momento do envio.

**Em aberto (não discutido):** comportamento ao exceder o limite de 64KB ([09:24] Larissa) no momento da inserção; relação entre `timestamp` do payload (ISO 8601) e o header `X-Timestamp`, definido como o momento do envio ([09:44] Diego); nomenclatura snake_case do payload frente ao camelCase do restante da API.

## Referências

- [09:43] Diego — formato do payload
- [09:44] Bruno — payload enxuto
- [09:44] Diego — `X-Timestamp` no envio
- [09:51] Bruno — pergunta payload renderizado vs `order_id`
- [09:52] Larissa — prefere snapshot
- [09:52] Diego — concorda
- [09:52] Bruno — decidido
- [09:18] Diego — DLQ guarda payload
- Código: `src/modules/orders/order.service.ts`
- ADRs relacionados: [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md)
