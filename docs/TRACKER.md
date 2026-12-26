# Tracker de rastreabilidade

Cada item com ID no [PRD](./PRD.md), no [RFC](./RFC.md), no [FDD](./FDD.md) e nos [ADRs](./adrs/) aparece aqui com a sua origem. Em `TRANSCRICAO`, a localização é a fala de `TRANSCRICAO.md` (`[hh:mm] Nome`); em `CODIGO`, o arquivo do repositório. **Proposto** marca o que o documento sugere e a reunião não definiu: a localização indica a fala ou o arquivo que motiva a proposta, não uma decisão.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Notificação recebida em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Nenhuma mudança confirmada sem evento registrado | TRANSCRICAO | [09:06] Diego |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Meta de entrega: três sprints, com revisão de segurança | TRANSCRICAO | [09:47] Larissa |
| PRD-CEN-01 | docs/PRD.md | Cenário de uso | Cliente assina só SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | docs/PRD.md | Cenário de uso | Reenvio após manutenção de duas horas do cliente | TRANSCRICAO | [09:16] Diego; [09:17] Larissa |
| PRD-CEN-03 | docs/PRD.md | Cenário de uso | Administrador reprocessa entrega esgotada | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| PRD-CEN-04 | docs/PRD.md | Cenário de uso | Cliente troca secret suspeita, com 24h para migrar | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| PRD-CEN-05 | docs/PRD.md | Cenário de uso | Cliente consulta o histórico para investigar evento não recebido (cenário proposto) | TRANSCRICAO | [09:34] Marcos |
| PRD-OOS-01 | docs/PRD.md | Fora de escopo | Email avisando o cliente de falhas | TRANSCRICAO | [09:37] Larissa |
| PRD-OOS-02 | docs/PRD.md | Fora de escopo | Dashboard visual | TRANSCRICAO | [09:40] Larissa |
| PRD-OOS-03 | docs/PRD.md | Fora de escopo | Rate limiting de envio | TRANSCRICAO | [09:39] Larissa |
| PRD-OOS-04 | docs/PRD.md | Fora de escopo | Receber webhooks dos clientes | TRANSCRICAO | [09:02] Marcos |
| PRD-OOS-05 | docs/PRD.md | Fora de escopo | Arquivamento de eventos entregues | TRANSCRICAO | [09:08] Diego |
| PRD-OOS-06 | docs/PRD.md | Fora de escopo | Garantia de ordem global entre pedidos | TRANSCRICAO | [09:13] Larissa |
| PRD-OOS-07 | docs/PRD.md | Fora de escopo | Entrega exactly-once | TRANSCRICAO | [09:25] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com cliente, URL e status; secret gerada e devolvida | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Listar os webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Escolher por webhook os status que geram notificação | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Notificar a mudança com dados básicos do pedido, sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Enviar assinatura e identificadores do evento e do webhook | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Rotacionar secret, anterior válida por 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Consultar as últimas 100 entregas de um webhook | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Reenviar falhas, até 5 tentativas com intervalos crescentes | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Guardar separadamente entregas esgotadas, com o motivo | TRANSCRICAO | [09:18] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Administrador reprocessa entrega guardada | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Registrar quem fez cada reprocessamento | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | CRUD para qualquer role autenticada por enquanto; replay só ADMIN | TRANSCRICAO | [09:37] Sofia; [09:36] Larissa |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência abaixo de 10s; verificação de eventos a cada 2s | TRANSCRICAO | [09:02] Marcos; [09:10] Larissa |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Sem resposta em 10s conta como falha | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Payload de até 64KB; acima é erro | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-04 | docs/PRD.md | Restrição | Somente URLs https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | HMAC-SHA256 com secret única por webhook | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Entrega at-least-once; cliente deduplica | TRANSCRICAO | [09:26] Larissa |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Mudança de status e registro do evento são atômicos | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Entrega roda separada da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-09 | docs/PRD.md | Restrição | Sem infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| PRD-NFR-10 | docs/PRD.md | Restrição | Ordem só por pedido e com um único processador | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| PRD-DEC-01 | docs/PRD.md | Trade-off | Outbox: não perde evento, em troca de acúmulo de eventos no MySQL | TRANSCRICAO | [09:06] Diego; [09:07] Bruno; [09:08] Diego; [09:08] Larissa |
| PRD-DEC-02 | docs/PRD.md | Trade-off | Worker com polling: isolamento e simplicidade, até 2s de espera | TRANSCRICAO | [09:10] Larissa; [09:11] Diego |
| PRD-DEC-03 | docs/PRD.md | Trade-off | Retry e DLQ: tolera indisponibilidade longa, falha demora a se confirmar | TRANSCRICAO | [09:17] Diego; [09:18] Diego |
| PRD-DEC-04 | docs/PRD.md | Trade-off | HMAC por endpoint: isolamento entre clientes, várias secrets a gerir | TRANSCRICAO | [09:21] Sofia; [09:22] Sofia |
| PRD-DEC-05 | docs/PRD.md | Trade-off | At-least-once: simplicidade, cliente deduplica | TRANSCRICAO | [09:25] Diego; [09:26] Larissa |
| PRD-DEC-06 | docs/PRD.md | Trade-off | Reuso dos padrões: menor risco, herda os limites atuais | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-07 | docs/PRD.md | Trade-off | Snapshot: evento fiel ao momento, dado pode chegar desatualizado | TRANSCRICAO | [09:52] Larissa; [09:52] Bruno |
| PRD-DEP-01 | docs/PRD.md | Dependência | Alteração em changeStatus proposta por Bruno (time de Pedidos) | TRANSCRICAO | [09:40] Bruno |
| PRD-DEP-02 | docs/PRD.md | Dependência | Revisão de segurança de ao menos dois dias úteis | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-03 | docs/PRD.md | Dependência | Documentação de integração no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Cliente expõe https, valida assinatura e deduplica | TRANSCRICAO | [09:23] Sofia; [09:20] Sofia; [09:25] Diego |
| PRD-DEP-05 | docs/PRD.md | Dependência | Revisão do design com Bruno e Diego antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-RISK-01 | docs/PRD.md | Risco | Atraso frente ao prazo da Atlas (probabilidade e impacto avaliados na redação) | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos; [09:46] Larissa |
| PRD-RISK-02 | docs/PRD.md | Risco | Cliente indisponível além da janela de reenvio | TRANSCRICAO | [09:16] Diego |
| PRD-RISK-03 | docs/PRD.md | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-04 | docs/PRD.md | Risco | Cliente processa evento duplicado | TRANSCRICAO | [09:24] Diego |
| PRD-RISK-05 | docs/PRD.md | Risco | Usuário configura webhook de outro cliente | TRANSCRICAO | [09:32] Larissa; [09:37] Sofia |
| PRD-RISK-06 | docs/PRD.md | Risco | Rajada de chamadas sobrecarrega o cliente | TRANSCRICAO | [09:38] Diego; [09:39] Diego |
| PRD-CA-01 | docs/PRD.md | Critério de aceite | Cadastro https devolve secret; http é recusado | TRANSCRICAO | [09:23] Sofia; [09:31] Marcos |
| PRD-CA-02 | docs/PRD.md | Critério de aceite | Cliente disponível recebe em menos de 10s | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-03 | docs/PRD.md | Critério de aceite | Só os status escolhidos geram notificação | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| PRD-CA-04 | docs/PRD.md | Critério de aceite | Indisponibilidade de duas horas não exige intervenção | TRANSCRICAO | [09:16] Diego; [09:17] Larissa |
| PRD-CA-05 | docs/PRD.md | Critério de aceite | Assinatura validável, inclusive nas 24h após rotação | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia |
| PRD-CA-06 | docs/PRD.md | Critério de aceite | Histórico mostra o resultado de cada entrega | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-07 | docs/PRD.md | Critério de aceite | Só ADMIN reprocessa, com registro de quem fez | TRANSCRICAO | [09:36] Sofia; [09:36] Larissa |
| PRD-TST-01 | docs/PRD.md | Teste | Testes ponta a ponta na entrega, junto com a integração no order.service | TRANSCRICAO | [09:46] Larissa |
| PRD-TST-02 | docs/PRD.md | Teste | Cenários dos clientes a validar (seleção proposta) | TRANSCRICAO | [09:02] Marcos; [09:16] Diego; [09:21] Sofia; [09:33] Marcos; [09:36] Sofia |
| PRD-TST-03 | docs/PRD.md | Teste | Sem registro do evento, o status do pedido não muda | TRANSCRICAO | [09:40] Bruno |
| PRD-TST-04 | docs/PRD.md | Teste | Revisão de segurança de HMAC e geração de secret antes do deploy | TRANSCRICAO | [09:46] Sofia |
| RFC-PROP-01 | docs/RFC.md | Proposta | Captura na outbox dentro da transação, com filtro e snapshot | TRANSCRICAO | [09:06] Diego; [09:34] Bruno; [09:40] Bruno; [09:52] Larissa |
| RFC-PROP-02 | docs/RFC.md | Proposta | Worker único e separado, polling de 2s e timeout de 10s | TRANSCRICAO | [09:09] Diego; [09:11] Diego; [09:12] Diego; [09:30] Bruno; [09:42] Diego |
| RFC-PROP-03 | docs/RFC.md | Proposta | Retry com backoff, DLQ e replay só ADMIN | TRANSCRICAO | [09:17] Larissa; [09:18] Diego; [09:36] Sofia |
| RFC-PROP-04 | docs/RFC.md | Proposta | HTTPS, HMAC-SHA256 por endpoint, rotação e limite de 64KB | TRANSCRICAO | [09:22] Sofia; [09:23] Sofia; [09:24] Larissa |
| RFC-PROP-05 | docs/RFC.md | Proposta | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| RFC-PROP-06 | docs/RFC.md | Proposta | Autoatendimento por API, sem interface visual | TRANSCRICAO | [09:31] Marcos; [09:33] Bruno; [09:34] Marcos; [09:21] Sofia; [09:40] Larissa |
| RFC-PROP-07 | docs/RFC.md | Proposta | Módulo, erros e infraestrutura de código já existentes | TRANSCRICAO | [09:27] Bruno; [09:29] Bruno; [09:30] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Chamada HTTP síncrona no serviço de pedidos | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams ou fila externa | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger de banco para acordar o worker | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Retry indefinido (e o extremo de 3 tentativas) | TRANSCRICAO | [09:15] Diego; [09:16] Diego |
| RFC-ALT-05 | docs/RFC.md | Trade-off | Exactly-once descartado; deduplicação passa ao cliente | TRANSCRICAO | [09:25] Diego; [09:25] Sofia |
| RFC-ALT-06 | docs/RFC.md | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| RFC-QA-01 | docs/RFC.md | Questão em aberto | Se o envio inicial conta entre as 5 tentativas | TRANSCRICAO | [09:17] Larissa; [09:17] Diego |
| RFC-QA-02 | docs/RFC.md | Questão em aberto | Ordem por pedido sob retry (identificada na revisão) | TRANSCRICAO | [09:12] Diego; [09:17] Larissa |
| RFC-QA-03 | docs/RFC.md | Questão em aberto | Como assinar durante a rotação de secret | TRANSCRICAO | [09:21] Sofia |
| RFC-QA-04 | docs/RFC.md | Questão em aberto | Linha de outbox por evento ou por destino, e chave de deduplicação | TRANSCRICAO | [09:44] Sofia |
| RFC-QA-05 | docs/RFC.md | Questão em aberto | Efeito de payload acima de 64KB | TRANSCRICAO | [09:24] Larissa |
| RFC-QA-06 | docs/RFC.md | Questão em aberto | Rate limiting de saída: observar e decidir depois | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| RFC-QA-07 | docs/RFC.md | Questão em aberto | Quem pode gerir o webhook de qual cliente (checagem de posse) | TRANSCRICAO | [09:32] Larissa |
| RFC-QA-08 | docs/RFC.md | Questão em aberto | Recuperação de eventos presos em processando | TRANSCRICAO | [09:08] Diego |
| RFC-QA-09 | docs/RFC.md | Questão em aberto | Escala para vários workers sem perder a ordem | TRANSCRICAO | [09:13] Bruno; [09:13] Diego |
| RFC-QA-10 | docs/RFC.md | Questão em aberto | Endurecer as roles do CRUD de configuração | TRANSCRICAO | [09:36] Marcos; [09:37] Sofia |
| RFC-QA-11 | docs/RFC.md | Questão em aberto | Aviso por email em falhas: reavaliar após medir o impacto | TRANSCRICAO | [09:37] Marcos; [09:37] Larissa |
| RFC-RISK-01 | docs/RFC.md | Risco | Falha na outbox desfaz a mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-RISK-02 | docs/RFC.md | Risco | Exposição de eventos entre clientes sem checagem de posse | TRANSCRICAO | [09:32] Larissa; [09:37] Sofia |
| RFC-RISK-03 | docs/RFC.md | Risco | Prazo comercial da Atlas | TRANSCRICAO | [09:45] Marcos; [09:47] Marcos |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Padrão outbox no MySQL, na transação da mudança de status | TRANSCRICAO | [09:06] Diego; [09:08] Larissa |
| ADR-002 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Worker em processo separado com polling de 2s | TRANSCRICAO | [09:10] Larissa; [09:11] Diego |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Retry com backoff exponencial e DLQ em tabela separada | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256, secret por endpoint e rotação com 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | Entrega at-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| ADR-007 | docs/adrs/ADR-007-payload-snapshot-na-insercao.md | Decisão | Payload renderizado em snapshot na inserção | TRANSCRICAO | [09:52] Larissa; [09:52] Bruno |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | Evento registrado se, e somente se, a mudança for confirmada | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | Entrega abaixo de 10s, com polling de 2s | TRANSCRICAO | [09:02] Marcos; [09:10] Larissa |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | Nenhum I/O externo no processo da API | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | Sem infraestrutura nova, nos padrões do projeto | TRANSCRICAO | [09:07] Diego; [09:30] Larissa |
| FDD-ESC-01 | docs/FDD.md | Escopo | Incluído: tabelas, publicação, módulo, worker e endpoints | TRANSCRICAO | [09:33] Bruno; [09:40] Bruno; [09:18] Diego |
| FDD-ESC-02 | docs/FDD.md | Fora de escopo | Itens descartados ou adiados na reunião | TRANSCRICAO | [09:37] Larissa; [09:39] Larissa; [09:40] Larissa; [09:02] Marcos; [09:08] Diego; [09:13] Diego; [09:25] Diego |
| FDD-ESC-03 | docs/FDD.md | Fora de escopo | Evento na criação do pedido (proposto; create não passa por changeStatus) | CODIGO | src/modules/orders/order.service.ts |
| FDD-DADOS-01 | docs/FDD.md | Modelo de dados | Tabela de configuração webhooks (colunas propostas) | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | docs/FDD.md | Modelo de dados | Tabela webhook_outbox com estados e índices (colunas propostas) | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-03 | docs/FDD.md | Modelo de dados | Tabela webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-04 | docs/FDD.md | Modelo de dados | Tabela webhook_deliveries para o histórico (proposta) | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-05 | docs/FDD.md | Restrição | Secret recuperável para assinar; cifragem em repouso não discutida (análise proposta) | TRANSCRICAO | [09:20] Sofia |
| FDD-DADOS-06 | docs/FDD.md | Restrição | IDs UUID como no resto do projeto | TRANSCRICAO | [09:51] Larissa |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Criação do evento na outbox dentro da transação, filtrado por status | TRANSCRICAO | [09:34] Bruno; [09:40] Bruno; [09:41] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Worker lê pendentes a cada 2s e envia (detalhes do ciclo: proposto) | TRANSCRICAO | [09:09] Diego; [09:08] Diego; [09:30] Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Retry 1m/5m/30m/2h/12h; volta a PENDING (proposto) | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | Envio à DLQ; transação e remoção da outbox (proposto) | TRANSCRICAO | [09:15] Diego; [09:18] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | Replay manual recoloca como PENDING e registra o usuário | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-FLUXO-06 | docs/FDD.md | Fluxo | Rotação de secret com 24h de convivência; assinatura no intervalo em aberto | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /api/v1/webhooks, cadastro (caminho proposto) | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /api/v1/customers/:customerId/webhooks, listagem (caminho proposto) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | PATCH /api/v1/webhooks/:id, edição (caminho proposto) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | DELETE /api/v1/webhooks/:id, remoção (caminho proposto) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | POST /api/v1/webhooks/:id/rotate-secret, rotação (caminho proposto) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | GET /api/v1/webhooks/:id/deliveries, histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | POST de replay da dead letter, só ADMIN (status 202 proposto) | TRANSCRICAO | [09:18] Diego; [09:35] Diego; [09:36] Larissa |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Requisição de saída: payload e headers (método POST proposto) | TRANSCRICAO | [09:43] Diego; [09:44] Diego; [09:44] Sofia |
| FDD-ERR-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND para webhook inexistente | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL para URL inválida ou sem https | TRANSCRICAO | [09:28] Bruno; [09:23] Sofia |
| FDD-ERR-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED, motivo interno; gatilho não definido na reunião | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE acima de 64KB (código proposto) | TRANSCRICAO | [09:24] Larissa; [09:29] Larissa |
| FDD-ERR-05 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND no replay (código proposto) | TRANSCRICAO | [09:18] Diego; [09:29] Larissa |
| FDD-ERR-06 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT, motivo de falha (código proposto) | TRANSCRICAO | [09:42] Diego; [09:29] Larissa |
| FDD-ERR-07 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_FAILED, motivo de falha (código proposto) | TRANSCRICAO | [09:18] Diego; [09:29] Larissa |
| FDD-VAL-01 | docs/FDD.md | Proposta | https validado no service para responder WEBHOOK_INVALID_URL (proposto) | TRANSCRICAO | [09:23] Sofia; [09:28] Bruno |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10s por chamada | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Backoff 1m/5m/30m/2h/12h; próximo envio persistido (proposto) | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | docs/FDD.md | Resiliência | Fallback em DLQ com replay; sem canal alternativo | TRANSCRICAO | [09:18] Diego; [09:37] Larissa |
| FDD-RES-04 | docs/FDD.md | Resiliência | Worker isolado da API | TRANSCRICAO | [09:11] Diego |
| FDD-RES-05 | docs/FDD.md | Resiliência | Encerramento em SIGINT/SIGTERM como na API (proposto) | CODIGO | src/server.ts |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logs estruturados com Pino; nomes de eventos propostos | TRANSCRICAO | [09:29] Bruno; [09:36] Sofia |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Métricas de fila, entrega e latência (proposto; não discutidas na reunião) | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Sem tracing hoje; correlacionar pelo eventId (proposto) | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | Ampliar a redação de secrets e assinatura no logger (proposto) | CODIGO | src/shared/logger/index.ts |
| FDD-DEP-01 | docs/FDD.md | Dependência | Nenhuma dependência nova | CODIGO | package.json |
| FDD-DEP-02 | docs/FDD.md | Restrição | Nova migration, sem editar a inicial | CODIGO | prisma/migrations/20260519182739_init/migration.sql |
| FDD-DEP-03 | docs/FDD.md | Compatibilidade | Mudança de status passa a falhar se a outbox falhar | TRANSCRICAO | [09:40] Bruno |
| FDD-DEP-04 | docs/FDD.md | Compatibilidade | orderId sem FK para não quebrar a remoção de pedido (proposto) | CODIGO | src/modules/orders/order.service.ts |
| FDD-DEP-05 | docs/FDD.md | Compatibilidade | FK para customers exige definir onDelete (P2003 não tratado) | CODIGO | src/middlewares/error.middleware.ts |
| FDD-DEP-06 | docs/FDD.md | Dependência | Segundo processo na implantação (npm run worker) | TRANSCRICAO | [09:11] Larissa |
| FDD-DEP-07 | docs/FDD.md | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-CA-01 | docs/FDD.md | Critério de aceite | Linha na outbox só com mudança confirmada | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-02 | docs/FDD.md | Critério de aceite | Status não assinado não cria linha | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de aceite | Payload mantém o estado do momento da mudança | TRANSCRICAO | [09:52] Larissa |
| FDD-CA-04 | docs/FDD.md | Critério de aceite | Assinatura verificável; http recusado | TRANSCRICAO | [09:20] Sofia; [09:23] Sofia; [09:31] Marcos |
| FDD-CA-05 | docs/FDD.md | Critério de aceite | Timeout de 10s vira falha e segue o backoff | TRANSCRICAO | [09:42] Diego; [09:17] Larissa |
| FDD-CA-06 | docs/FDD.md | Critério de aceite | Tentativas esgotadas: evento na DLQ e fora da outbox (remoção proposta) | TRANSCRICAO | [09:15] Diego; [09:18] Diego |
| FDD-CA-07 | docs/FDD.md | Critério de aceite | Replay só ADMIN, com registro do usuário | TRANSCRICAO | [09:36] Sofia; [09:36] Larissa |
| FDD-CA-08 | docs/FDD.md | Critério de aceite | Secret antiga válida por 24h após a rotação | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-09 | docs/FDD.md | Critério de aceite | Reiniciar a API não interrompe entregas | TRANSCRICAO | [09:11] Diego |
| FDD-CA-10 | docs/FDD.md | Critério de aceite | Nenhuma secret em log (proposto) | TRANSCRICAO | [09:22] Diego |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent com o tx (posição proposta) | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | AppError como base das classes de erro de webhook | CODIGO | src/shared/errors/app-error.ts |
| FDD-INT-03 | docs/FDD.md | Integração | Subclasses HTTP que aceitam código próprio | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-04 | docs/FDD.md | Integração | Middleware de erro serve AppError sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração | authenticate nas rotas e requireRole no replay | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | Montar as rotas de webhook (montagem proposta) e compor os controllers | CODIGO | src/routes/index.ts; src/app.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Novos models e relação com Customer | CODIGO | prisma/schema.prisma |
| FDD-INT-08 | docs/FDD.md | Integração | Script worker no padrão do start (comando proposto) | CODIGO | package.json |
| FDD-INT-09 | docs/FDD.md | Integração | server.ts como modelo do bootstrap do worker; cliente Prisma via database.ts (proposto) | CODIGO | src/server.ts; src/config/database.ts |
| FDD-INT-10 | docs/FDD.md | Integração | Reutilizar o logger e ampliar a lista redact | CODIGO | src/shared/logger/index.ts |
| FDD-INT-11 | docs/FDD.md | Integração | Incluir as novas tabelas na limpeza dos testes e manter o padrão de testes | CODIGO | tests/setup.ts |
| FDD-RISK-01 | docs/FDD.md | Risco | Envio em série: endpoint lento atrasa a fila | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| FDD-RISK-02 | docs/FDD.md | Risco | Worker morre com linhas em processando (recuperação proposta) | TRANSCRICAO | [09:08] Diego; [09:24] Diego |
| FDD-RISK-03 | docs/FDD.md | Risco | Secrets legíveis no banco e nas respostas | TRANSCRICAO | [09:21] Bruno; [09:22] Diego |
| FDD-RISK-04 | docs/FDD.md | Risco | Tabelas crescem sem arquivamento | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-05 | docs/FDD.md | Risco | Transação de changeStatus fica mais longa | TRANSCRICAO | [09:04] Bruno |
| FDD-QA-01 | docs/FDD.md | Questão em aberto | Se o replay preserva o event_id | TRANSCRICAO | [09:18] Diego; [09:25] Diego |
| FDD-QA-02 | docs/FDD.md | Questão em aberto | Critério de sucesso e formatos de X-Signature e X-Timestamp | TRANSCRICAO | [09:44] Diego |
| FDD-QA-03 | docs/FDD.md | Questão em aberto | Destino dos pendentes de webhook removido ou desativado | TRANSCRICAO | [09:33] Bruno |
| FDD-QA-04 | docs/FDD.md | Questão em aberto | Se a criação do pedido gera evento | CODIGO | src/modules/orders/order.service.ts |
| FDD-QA-05 | docs/FDD.md | Questão em aberto | Papel do estado FAILED | TRANSCRICAO | [09:08] Diego |
| FDD-QA-06 | docs/FDD.md | Questão em aberto | Nome do arquivo do processador | TRANSCRICAO | [09:28] Bruno |
| FDD-QA-07 | docs/FDD.md | Questão em aberto | Tamanho do lote e configuração de polling e timeout | CODIGO | src/config/env.ts |
| FDD-QA-08 | docs/FDD.md | Questão em aberto | Onde e por quanto tempo guardar o histórico; limite de 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-QA-09 | docs/FDD.md | Questão em aberto | Rotação repetida dentro das 24h | TRANSCRICAO | [09:21] Sofia |
