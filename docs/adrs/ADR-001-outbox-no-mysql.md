# ADR-001: Padrão Outbox no MySQL

**Data:** Reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
**Decisores:** Larissa (Tech Lead, fecha a decisão), Diego (propõe), Bruno (aponta o ponto de integração); confirmação final de Diego, Bruno e Sofia em [09:49]
**Fonte:** [09:03]–[09:08], [09:40]–[09:41], [09:48]

## Status

Aceita. Fechada em [09:08] Larissa: "Tá decidido então: outbox em MySQL".

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) querem ser notificados quando o status do pedido muda; hoje fazem polling em `GET /orders`. Abaixo de 10 segundos já é "tempo real" para eles ([09:02] Marcos).

A mudança de status já é uma transação pesada: `OrderService.changeStatus` em `src/modules/orders/order.service.ts` roda `this.prisma.$transaction` e atualiza o pedido, grava `order_status_history` (via `tx.orderStatusHistory.create`) e movimenta estoque. O código não tem hoje nada de eventos, filas ou webhooks.

Requisito: se a transação commitou, o evento existe; se deu rollback, o evento some. O time é pequeno ([09:07] Diego).

## Decisão

Adotar o padrão outbox no MySQL existente. Na mesma transação SQL de `changeStatus`, inserir uma linha na tabela `webhook_outbox` com o evento. Se a inserção falhar, a transação inteira sofre rollback ([09:40] Bruno): "Não pode ter caso de status mudar e evento não sair". Um worker separado lê a tabela e dispara o HTTP (ver [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md)).

Detalhes decididos na reunião:
- Estados da linha: pendente, processando, falhou, entregue; índices em status e `created_at`; o worker lê só pendentes, em batch pequeno ([09:08] Diego).
- ID da outbox em UUID, padrão do projeto ([09:51] Larissa); no código, `prisma/schema.prisma` usa `String @id @default(uuid()) @db.Char(36)`.
- O evento só é inserido se algum webhook do customer quer aquele status ([09:34] Bruno).
- A função de inserção e o conteúdo gravado estão em [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md) e [ADR-007](./ADR-007-payload-snapshot-na-insercao.md).

## Alternativas Consideradas

1. **HTTP síncrono dentro do `OrderService`.** Rejeitada: cliente lento trava mudança de status de outros pedidos; cliente fora do ar forçaria rollback da mudança ([09:04] Bruno; [09:06] Diego: "Síncrono está fora de questão").
2. **Redis Streams ou similar / Redis Cluster.** Rejeitada: exigiria subir mais infra ([09:07] Larissa); "Subir Redis Cluster pra isso é overengineering" ([09:07] Diego).

## Consequências

### Positivas
- Consistência: sem estado em que o status mudou e o evento se perdeu (commit/rollback conjuntos, [09:06] Diego).
- Sem infraestrutura nova; usa o MySQL e o Prisma existentes.
- Falha ou lentidão do cliente não afeta a transação de pedidos.

### Negativas
- Mais uma escrita dentro da transação de `changeStatus`, já descrita como pesada.
- A tabela cresce; o arquivamento de linhas entregues (cerca de 30 dias) ficou fora do escopo da feature ([09:08] Diego).
- Entrega vira assíncrona: latência depende do polling ([ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md)).

Trade-off: abre-se mão de uma fila dedicada e reativa em troca de consistência transacional e zero infra nova, ao custo de carga extra no MySQL e de tabela a manter.

**Em aberto:** linhas presas em "processando" ([RFC-QA-08](../RFC.md#questões-em-aberto)); evento na criação do pedido nos [pontos em aberto do FDD](../FDD.md#pontos-em-aberto). As colunas propostas estão no [modelo de dados do FDD](../FDD.md#modelo-de-dados-proposto).

## Referências

- [09:03] Larissa — pergunta síncrono vs fila/outbox
- [09:04] Bruno — por que síncrono não serve
- [09:06] Diego — descrição do outbox
- [09:07] Larissa — alternativa Redis Streams
- [09:07] Diego — Redis Cluster é overengineering
- [09:08] Diego — estados e índices
- [09:08] Larissa — decisão
- [09:40] Bruno — alteração em `changeStatus`
- [09:41] Diego — "Essencial"
- [09:51] Larissa — UUID
- Código: `src/modules/orders/order.service.ts`, `prisma/schema.prisma`
- ADRs relacionados: [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md), [ADR-007](./ADR-007-payload-snapshot-na-insercao.md)
