# RFC — Webhooks de notificação de status de pedidos

## Metadados

- **Autor:** redigido a partir da reunião; responsável: Larissa (Tech Lead), que se comprometeu a abrir o documento de design ([09:50] Larissa)
- **Status:** Em revisão
- **Data do documento:** 2026-12-26 (redação). A transcrição não registra a data de calendário da reunião, só que foi numa quinta-feira, 09:00
- **Revisores:** Larissa (Tech Lead, também responsável pelo documento), Marcos (Product Manager), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Engenharia de Segurança)
- **Documentos relacionados:** [PRD](./PRD.md) (problema e escopo), [FDD](./FDD.md) (implementação)

## Resumo executivo (TL;DR)

Quando o status de um pedido mudar, a plataforma avisará por HTTP os clientes B2B que assinaram aquele status. O evento é gravado numa outbox no MySQL, na mesma transação da mudança de status, e um worker em processo separado o entrega com assinatura HMAC-SHA256, retry com backoff e DLQ. A entrega é at-least-once. Não há infraestrutura nova. Prazo estimado: três sprints, com a revisão de segurança incluída ([09:47] Larissa).

Pede-se revisão sobretudo das [questões em aberto](#questões-em-aberto), várias delas necessárias antes de codar.

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente notificação em tempo real de mudança de status. Hoje consultam `GET /orders` periodicamente, o que deixa a integração lenta e cara; a Atlas sugeriu migrar para um concorrente se não houver entrega até o fim do trimestre ([09:00] Marcos). Para eles, abaixo de 10 segundos já é tempo real ([09:02] Marcos).

A aplicação não tem eventos, filas nem webhooks. A mudança de status (`OrderService.changeStatus`, em `src/modules/orders/order.service.ts`) já é uma transação que atualiza o pedido, grava o histórico e, conforme a transição, debita ou repõe estoque. Qualquer solução precisa não perder eventos de mudanças confirmadas, não notificar mudanças desfeitas e não acoplar essa transação à disponibilidade do cliente ([09:04] Bruno).

O fluxo é somente de saída: os clientes recebem, não enviam ([09:02] Marcos).

## Proposta técnica

```mermaid
flowchart LR
  A[API: changeStatus] -->|mesma transação| O[(webhook_outbox)]
  W[Worker: processo separado] -->|polling 2s| O
  W -->|HTTPS assinado| C[Endpoint do cliente]
  W -->|tentativas esgotadas| D[(webhook_dead_letter)]
  D -->|replay manual ADMIN| O
```

1. **RFC-PROP-01 — Captura.** `changeStatus` grava o evento na outbox dentro da própria transação, apenas se algum webhook do cliente assina o novo status. Se a gravação falhar, a mudança de status sofre rollback. O payload é um snapshot do momento da mudança.
2. **RFC-PROP-02 — Entrega.** Um worker próprio, com seu PrismaClient, lê os pendentes a cada 2 segundos e chama o endpoint do cliente, com timeout de 10 segundos. Há um único worker.
3. **RFC-PROP-03 — Falhas.** Retry com backoff 1m/5m/30m/2h/12h (5 tentativas; ver RFC-QA-01). Esgotadas, o evento vai para uma DLQ em tabela separada, com replay manual restrito a ADMIN e registrado em log.
4. **RFC-PROP-04 — Segurança.** HTTPS obrigatório; corpo assinado com HMAC-SHA256, secret única por endpoint, rotação com 24h de convivência; limite de 64KB por payload.
5. **RFC-PROP-05 — Semântica.** At-least-once; o cliente deduplica pelo `X-Event-Id`.
6. **RFC-PROP-06 — Autoatendimento por API.** Cadastro, edição, remoção, listagem, rotação de secret e histórico de entregas. Sem interface visual.
7. **RFC-PROP-07 — Aderência ao código.** Módulo `src/modules/webhooks` (novo, a criar) no padrão dos demais, entry-point `src/worker.ts` (novo, a criar), erros `WEBHOOK_*` sobre `AppError`, Pino, middleware de erro e Zod já existentes.

Contratos, fluxos, modelo de dados e matriz de erros estão no [FDD](./FDD.md).

## Alternativas consideradas

- **RFC-ALT-01 — Chamada HTTP síncrona no serviço de pedidos.** Descartada: um cliente lento travaria mudanças de status de outros pedidos e um cliente fora do ar forçaria rollback ([09:04] Bruno; [09:06] Diego). Trade-off: seria o caminho mais curto, mas amarra a operação interna à disponibilidade de terceiros.
- **RFC-ALT-02 — Redis Streams ou fila externa.** Descartada: exigiria subir e operar infraestrutura nova num time pequeno ([09:07] Larissa; [09:07] Diego). Trade-off: abre-se mão de consumo reativo em troca de reaproveitar o MySQL e ter atomicidade na própria transação.
- **RFC-ALT-03 — Trigger de banco para acordar o worker.** Descartada: o MySQL não tem equivalente ao NOTIFY/LISTEN e a trigger não notifica processo externo ([09:09] Diego). Trade-off: polling custa até 2s de atraso e consultas periódicas, mas é simples e cabe nos 10s.
- **RFC-ALT-04 — Retry indefinido.** Descartado: eventos ficariam pendurados para sempre se o cliente sumisse ([09:15] Diego). Trade-off: com teto, indisponibilidades maiores que a janela exigem replay manual. O extremo oposto, 3 tentativas, também foi recusado por não cobrir uma manutenção de duas horas ([09:16] Diego).
- **RFC-ALT-05 — Exactly-once.** Descartado: exigiria coordenação dos dois lados ([09:25] Diego). Trade-off: at-least-once transfere a deduplicação para o cliente ([09:25] Sofia).
- **RFC-ALT-06 — Secret global da plataforma.** Descartada: um vazamento comprometeria todos ([09:21] Sofia). Trade-off: secret por endpoint exige armazenar, rotacionar e proteger várias.

## Questões em aberto

- **RFC-QA-01 — O que conta como tentativa?** *(identificada na revisão, não discutida na reunião)* A decisão fala em "5 tentativas" com cinco intervalos ([09:17] Larissa). Os cerca de 15 horas "entre primeira falha e última tentativa" ([09:17] Diego) só fecham com envio inicial mais cinco retentativas. Precisa de confirmação.
- **RFC-QA-02 — Ordem por pedido sob retry.** *(identificada na revisão, não discutida na reunião)* A ordem por `order_id` foi assumida com um único worker ([09:12] Diego), mas um evento em backoff pode ser ultrapassado por um posterior do mesmo pedido. Bloquear os seguintes daquele pedido ou aceitar a inversão e documentar?
- **RFC-QA-03 — Assinatura durante a rotação.** *(identificada na revisão, não discutida na reunião)* A secret antiga vale por 24h em paralelo ([09:21] Sofia), mas não se definiu se o envio leva duas assinaturas ou qual secret assina.
- **RFC-QA-04 — Vários webhooks por cliente.** *(identificada na revisão, não discutida na reunião)* A reunião prevê clientes com mais de um endpoint ([09:44] Sofia), mas não se a outbox guarda uma linha por evento ou uma por destino. O FDD propõe uma por destino, com o mesmo `event_id`; nesse caso o cliente precisa deduplicar pelo par (`X-Webhook-Id`, `X-Event-Id`), porque só pelo `X-Event-Id` descartaria a entrega ao segundo endpoint. A alternativa é um `event_id` por destino.
- **RFC-QA-05 — Payload acima de 64KB.** *(identificada na revisão, não discutida na reunião)* Decidiu-se erro, sem truncar ([09:24] Larissa). Falta definir o efeito: abortar a mudança de status ou registrar só a falha do webhook.
- **RFC-QA-06 — Rate limiting de saída.** *(levantada na reunião [09:38] Diego)* Um cliente com 50 mudanças por minuto receberia 50 chamadas; ficou "observar e decidir depois" ([09:39] Larissa).
- **RFC-QA-07 — Quem pode gerir o webhook de qual cliente?** *(identificada na revisão, não discutida na reunião)* O `customerId` vem do body ou do path, não do JWT ([09:32] Larissa). Não há vínculo usuário–cliente no schema nem checagem de posse decidida.
- **RFC-QA-08 — Eventos presos em "processando".** *(identificada na revisão, não discutida na reunião)* O estado foi citado ([09:08] Diego), sem regra de recuperação se o worker cair no meio de um envio.
- **RFC-QA-09 — Escala para vários workers.** *(levantada na reunião [09:13] Bruno)* Com workers em paralelo a ordem se perde; particionar por `order_id` ou usar lock pessimista ficou como "problema do futuro" ([09:13] Diego).
- **RFC-QA-10 — Endurecer as roles do CRUD de configuração.** *(levantada na reunião [09:36] Marcos)* Qualquer role autenticada é aceita "por enquanto"; "mais pra frente a gente pode endurecer" ([09:37] Sofia).
- **RFC-QA-11 — Aviso por email em caso de falha.** *(levantada na reunião [09:37] Marcos)* Fora desta fase; reavaliar "depois que a gente medir o impacto" ([09:37] Larissa).

## Impacto e riscos

**Impacto:** alteração no caminho crítico de pedidos; novas tabelas e migration; mais um processo para implantar e monitorar; novos endpoints; clientes precisam validar HMAC e deduplicar. A revisão de segurança pede ao menos dois dias úteis antes do deploy ([09:46] Sofia).

- **RFC-RISK-01 — A outbox entra no caminho crítico.** Falha na gravação do evento desfaz a mudança de status, por decisão ([09:40] Bruno). Mitigação: função pequena sobre o `tx` existente, sem I/O externo.
- **RFC-RISK-02 — Exposição entre clientes.** Sem checagem de posse, um usuário autenticado poderia apontar eventos de outro cliente para uma URL sua. Mitigação: resolver RFC-QA-07 na revisão de segurança.
- **RFC-RISK-03 — Prazo comercial.** A Atlas quer a entrega até o fim de novembro ([09:45] Marcos); a estimativa é de três sprints, sem datas de início definidas. Mitigação: Marcos confirma o prazo com o cliente ([09:47] Marcos) e o escopo adiado permanece fora.

Riscos de implementação (envio em série, linhas presas, duração da transação) estão no [FDD](./FDD.md#riscos-e-mitigação).

## Decisões relacionadas

- [ADR-001 — Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker em processo separado com polling](./adrs/ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-003 — Retry com backoff exponencial e DLQ](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-004 — HMAC-SHA256 com secret por endpoint](./adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005 — Entrega at-least-once com X-Event-Id](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006 — Reuso dos padrões do projeto](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007 — Payload em snapshot na inserção](./adrs/ADR-007-payload-snapshot-na-insercao.md)
