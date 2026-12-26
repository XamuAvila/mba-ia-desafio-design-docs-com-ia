# PRD — Webhooks de notificação de status de pedidos

Proposta técnica: [RFC](./RFC.md). Implementação: [FDD](./FDD.md).

## Resumo e contexto da feature

O Order Management System passará a avisar os sistemas dos clientes B2B quando o status de um pedido mudar. O cliente cadastra um endereço https, escolhe os status que quer ouvir e recebe uma requisição assinada a cada mudança. É um fluxo somente de saída ([09:02] Marcos). Hoje a aplicação não tem nenhum mecanismo de notificação externa.

## Problema e motivação

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente a notificação. Hoje consultam `GET /orders` de tempos em tempos, o que deixa a integração deles lenta e cara. A Atlas sugeriu migrar para um concorrente se não houver entrega até o fim do trimestre ([09:00] Marcos), e quer a feature até o fim de novembro ([09:45] Marcos).

## Público-alvo e cenários de uso

**Público:** os clientes B2B (seus sistemas recebem as notificações); os usuários do sistema que representam o cliente e fazem o cadastro via API ([09:32] Marcos); administradores que reprocessam falhas.

**Cenários:**

- **PRD-CEN-01** — O cliente cadastra um webhook só para `SHIPPED` e `DELIVERED` e passa a ser avisado desses eventos, sem consultar a lista de pedidos.
- **PRD-CEN-02** — O sistema do cliente sai do ar em uma manutenção de duas horas; as notificações são reenviadas quando ele volta.
- **PRD-CEN-03** — Uma entrega esgota as tentativas; um administrador a reprocessa depois que o cliente corrige o problema.
- **PRD-CEN-04** — O cliente suspeita que a secret vazou e gera outra, com 24 horas para migrar.
- **PRD-CEN-05** — O cliente consulta o histórico para descobrir por que não recebeu um evento.

## Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta |
|---|---|---|
| **PRD-OBJ-01** — Notificar em "tempo real" | tempo entre a mudança de status e o recebimento pelo cliente disponível | abaixo de 10 segundos ([09:02] Marcos) |
| **PRD-OBJ-02** — Não perder eventos | mudanças confirmadas, com webhook interessado, sem evento registrado | zero ([09:06] Diego) |
| **PRD-OBJ-03** — Entregar no prazo estimado (meta de entrega; o sucesso do produto se mede por OBJ-01 e OBJ-02) | sprints até produção, com revisão de segurança | 3 ([09:47] Larissa) |

## Escopo

### Incluído

Cadastro, edição, remoção e listagem de webhooks por API; filtro por status; notificação assinada de mudança de status; rotação de secret; reenvio automático; armazenamento de falhas definitivas; reprocessamento por administrador; histórico de entregas.

### Fora de escopo

- **PRD-OOS-01** — Email avisando o cliente de falhas no webhook: talvez próxima fase, depois de medir o impacto ([09:37] Larissa).
- **PRD-OOS-02** — Dashboard visual: só endpoints; o painel é projeto separado do frontend ([09:40] Larissa).
- **PRD-OOS-03** — Rate limiting de envio: observar e decidir depois ([09:39] Larissa).
- **PRD-OOS-04** — Receber webhooks dos clientes ([09:02] Marcos).
- **PRD-OOS-05** — Arquivamento de eventos entregues, após cerca de 30 dias ([09:08] Diego).
- **PRD-OOS-06** — Garantia de ordem global entre pedidos ([09:13] Larissa).
- **PRD-OOS-07** — Entrega exactly-once ([09:25] Diego).

## Requisitos funcionais

- **PRD-FR-01** — Cadastrar webhook informando cliente, URL e status desejados; a plataforma gera a secret e a devolve na criação ([09:31] Marcos; [09:32] Larissa).
- **PRD-FR-02** — Editar um webhook ([09:33] Bruno).
- **PRD-FR-03** — Remover um webhook ([09:33] Bruno).
- **PRD-FR-04** — Listar os webhooks de um cliente ([09:33] Bruno).
- **PRD-FR-05** — Escolher, por webhook, quais status geram notificação ([09:33] Marcos).
- **PRD-FR-06** — Notificar a mudança de status com identificação do evento e dados básicos do pedido, sem os itens ([09:43] Diego).
- **PRD-FR-07** — Enviar em cada notificação a assinatura e os identificadores do evento e do webhook ([09:44] Diego; [09:44] Sofia).
- **PRD-FR-08** — Rotacionar a secret por API, mantendo a anterior válida por 24 horas ([09:21] Sofia).
- **PRD-FR-09** — Consultar as últimas 100 entregas de um webhook: sucesso ou falha, payload, resposta e tempo de resposta ([09:34] Marcos).
- **PRD-FR-10** — Reenviar automaticamente entregas que falharem, até 5 tentativas com intervalos crescentes ([09:17] Larissa).
- **PRD-FR-11** — Guardar separadamente as entregas que esgotarem as tentativas, com o motivo da falha ([09:18] Diego).
- **PRD-FR-12** — Permitir que um administrador reprocesse uma entrega guardada ([09:18] Diego; [09:36] Sofia).
- **PRD-FR-13** — Registrar quem fez cada reprocessamento ([09:36] Sofia).

**PRD-FR-14** — O CRUD de configuração aceita qualquer role autenticada, por enquanto ([09:37] Sofia); o reprocessamento exige ADMIN ([09:36] Larissa).

## Requisitos não funcionais

- **PRD-NFR-01** — Latência percebida abaixo de 10 segundos ([09:02] Marcos); a plataforma verifica novos eventos a cada 2 segundos ([09:10] Larissa).
- **PRD-NFR-02** — Cliente que não responder em 10 segundos conta como falha ([09:42] Diego).
- **PRD-NFR-03** — Payload limitado a 64KB; acima disso é erro ([09:24] Larissa).
- **PRD-NFR-04** — Somente URLs https ([09:23] Sofia).
- **PRD-NFR-05** — Autenticidade e integridade por HMAC-SHA256, com secret única por webhook ([09:22] Sofia).
- **PRD-NFR-06** — Entrega at-least-once: o cliente pode receber duplicatas e deve deduplicar ([09:26] Larissa).
- **PRD-NFR-07** — Mudança de status e registro do evento são atômicos ([09:40] Bruno).
- **PRD-NFR-08** — A entrega roda separada da API; reiniciar a API não a interrompe ([09:11] Diego).
- **PRD-NFR-09** — Sem infraestrutura nova ([09:07] Diego).
- **PRD-NFR-10** — Ordem apenas por pedido e enquanto houver um único processador ([09:12] Diego; [09:13] Larissa); o efeito dos reenvios sobre a ordem está em aberto ([RFC-QA-02](./RFC.md#questões-em-aberto)).

## Decisões e trade-offs principais

| Decisão | O que se ganha / o que se paga |
|---|---|
| **PRD-DEC-01** — [Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md) | não perde evento, sem infra nova / eventos se acumulam no MySQL, o que pede índice e leitura em lotes; o arquivamento fica fora do escopo ([09:07] Bruno; [09:08] Diego) |
| **PRD-DEC-02** — [Worker separado com polling](./adrs/ADR-002-worker-em-processo-separado-com-polling.md) | isolamento e simplicidade / até 2s de espera, mais um processo |
| **PRD-DEC-03** — [Retry e DLQ](./adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) | tolera indisponibilidade longa / falha pode levar cerca de 15h a se confirmar |
| **PRD-DEC-04** — [HMAC por endpoint](./adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) | isolamento entre clientes / gestão de várias secrets |
| **PRD-DEC-05** — [At-least-once](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | simplicidade / cliente precisa deduplicar |
| **PRD-DEC-06** — [Reuso dos padrões](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md) | menor risco de implementação / herda limites atuais, como só duas roles |
| **PRD-DEC-07** — [Snapshot do payload](./adrs/ADR-007-payload-snapshot-na-insercao.md) | evento fiel ao momento / dado pode estar desatualizado na chegada |

## Dependências

- **PRD-DEP-01** — Alteração em `changeStatus`, proposta por Bruno (time de Pedidos) ([09:40] Bruno).
- **PRD-DEP-02** — Revisão de segurança da Sofia antes do deploy, mínimo de dois dias úteis ([09:46] Sofia).
- **PRD-DEP-03** — Documentação de integração no portal do desenvolvedor, incluindo deduplicação, por Marcos ([09:26] Marcos).
- **PRD-DEP-04** — Cliente expõe endpoint https ([09:23] Sofia), valida a assinatura ([09:20] Sofia) e deduplica ([09:25] Diego).
- **PRD-DEP-05** — Sessão de revisão do design com Bruno e Diego antes de codar ([09:50] Larissa).

## Riscos e mitigação

Probabilidade e impacto não foram classificados na reunião; são **avaliação de quem redigiu o documento**, a validar.

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| **PRD-RISK-01** — Atraso frente ao prazo pedido pela Atlas e perda do cliente | Média: 3 sprints estimados, sem data de início definida | Alto | confirmar o prazo com a Atlas ([09:47] Marcos); manter adiados fora do escopo |
| **PRD-RISK-02** — Cliente indisponível além da janela de reenvio | Baixa: o precedente citado é de duas horas ([09:16] Diego) | Médio | DLQ e reprocessamento manual |
| **PRD-RISK-03** — Vazamento de secret | Média: já houve caso ([09:22] Diego) | Alto | secret por webhook, rotação, não registrar em log, revisão de segurança |
| **PRD-RISK-04** — Cliente processa evento duplicado | Média | Médio | `X-Event-Id` e orientação no portal |
| **PRD-RISK-05** — Usuário configura webhook de outro cliente | Média: não há vínculo usuário–cliente no sistema | Alto | definir a regra antes do deploy ([RFC-QA-07](./RFC.md#questões-em-aberto)) |
| **PRD-RISK-06** — Rajada de chamadas sobrecarrega o cliente | Baixa | Médio | observar e decidir ([09:39] Diego) |

## Critérios de aceitação

- **PRD-CA-01** — Um webhook cadastrado com URL https recebe a secret; URL http é recusada.
- **PRD-CA-02** — Com o cliente disponível, a notificação chega em menos de 10 segundos.
- **PRD-CA-03** — Apenas os status escolhidos geram notificação.
- **PRD-CA-04** — Após uma indisponibilidade de duas horas do cliente, o evento é entregue sem intervenção.
- **PRD-CA-05** — O cliente valida a assinatura, inclusive com a secret anterior nas 24 horas após a rotação.
- **PRD-CA-06** — O histórico mostra o resultado de cada entrega.
- **PRD-CA-07** — Só ADMIN reprocessa, e fica registrado quem o fez.

## Estratégia de testes e validação

- **PRD-TST-01** — Testes ponta a ponta entram na estimativa de entrega, junto com a integração no `order.service` ([09:46] Larissa).
- **PRD-TST-02** — Cenários dos clientes a validar: notificação recebida em menos de 10 segundos; indisponibilidade de duas horas seguida de entrega; filtro por status; rotação de secret com 24 horas de convivência; reprocessamento só por administrador.
- **PRD-TST-03** — Garantia a validar: se o evento não puder ser registrado, o status do pedido não muda.
- **PRD-TST-04** — Revisão de segurança de HMAC e geração de secret pela Sofia antes do deploy ([09:46] Sofia).

Como testar está no [FDD](./FDD.md#integração-com-o-sistema-existente).
