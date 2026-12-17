# ADR-005: Entrega at-least-once com X-Event-Id

**Data:** Reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
**Decisores:** Larissa (Tech Lead, fecha), Diego (propõe); Sofia observa o custo para o cliente; Marcos assume a documentação
**Fonte:** [09:24]–[09:26], [09:44], [09:48]

## Status

Aceita. Fechada em [09:26] Larissa: "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão."

## Contexto

Com retry ([ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)) e replay de DLQ, o mesmo evento pode chegar mais de uma vez ao cliente: "Pode acontecer de o cliente receber o mesmo evento duas vezes. Ele tem que estar preparado" ([09:24] Diego). O cliente precisa de um jeito de diferenciar ([09:25] Bruno).

## Decisão

- Garantia de entrega at-least-once ([09:24] Diego).
- Cada evento recebe um UUID `event_id` quando entra na outbox, enviado no header `X-Event-Id`; é único por evento e o cliente deduplica por ele ([09:25] Diego).
- `X-Event-Id` integra o conjunto de headers de [09:44] Diego (`X-Event-Id`, `X-Signature`, `X-Timestamp`, `Content-Type: application/json`), ao qual Sofia somou `X-Webhook-Id`, com o id do endpoint ([09:44] Sofia; aceito em [09:45] Diego). O detalhe dos demais headers fica no FDD.
- Marcos documentará a regra, bem destacada, no portal de desenvolvedor ([09:26] Marcos).

## Alternativas Consideradas

1. **Exactly-once.** Rejeitada: "exigiria coordenação dos dois lados e fica muito mais complexo" ([09:25] Diego).
   - O padrão at-least-once com `event_id` é o de mercado: "Stripe faz assim, GitHub faz assim"; "resolve 99% dos casos" ([09:25] Diego).

## Consequências

### Positivas
- Sem protocolo de coordenação entre plataforma e cliente.
- Compatível com retry e replay: reenviar é seguro porque o cliente deduplica.
- `X-Event-Id` já nasce na inserção da outbox ([ADR-001](./ADR-001-outbox-no-mysql.md)), então é estável entre tentativas do mesmo evento.

### Negativas
- Passa responsabilidade ao cliente: "Isso joga responsabilidade pro cliente" ([09:25] Sofia), "Joga" ([09:25] Diego); quem não deduplicar processará eventos em dobro.
- A plataforma depende de documentação clara no portal para o cliente saber disso.

Trade-off: simplicidade e confiabilidade de entrega em troca de duplicatas possíveis e da obrigação de idempotência no cliente.

**Em aberto (não discutido):** se um replay de DLQ preserva o `event_id` original; a reunião não trata do caso. A ordem de entrega também não é garantida globalmente, só por `order_id` com um único worker ([ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md)).

## Referências

- [09:24] Diego — at-least-once
- [09:25] Bruno — como o cliente diferencia
- [09:25] Diego — `X-Event-Id`, padrão de mercado, exactly-once
- [09:25] Sofia — "joga responsabilidade pro cliente"
- [09:26] Marcos — documentação no portal
- [09:26] Larissa — decisão
- [09:44] Diego — lista de headers
- [09:44] Sofia — `X-Webhook-Id`
- [09:45] Diego — aceita `X-Webhook-Id`
- [09:48] Larissa — resumo
- Código: nenhum arquivo existente envolvido (a feature é nova; o código não tem eventos nem webhooks)
- ADRs relacionados: [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md), [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md)
