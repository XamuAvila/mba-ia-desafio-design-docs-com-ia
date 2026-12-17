# ADR-004: HMAC-SHA256 com secret por endpoint

**Data:** Reunião técnica de quinta-feira, 09:00 (data do calendário não registrada na transcrição)
**Decisores:** Sofia (Engenheira de Segurança, propõe e fecha em [09:22]), com apoio de Diego; resumo confirmado por Larissa em [09:48]
**Fonte:** [09:19]–[09:23], [09:31], [09:46], [09:48]

## Status

Aceita. Fechada em [09:22] Sofia: "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h".

## Contexto

Os eventos carregam dados de pedidos e saem para um endpoint fora da infra da plataforma. O cliente precisa validar que a requisição veio da plataforma e que ninguém adulterou o payload ([09:19] Sofia). Diego lembrou que já houve cliente que vazou secret em log da própria aplicação ([09:22] Diego).

## Decisão

- Assinar o corpo do request com HMAC-SHA256; a assinatura vai no header `X-Signature` e o cliente verifica do lado dele ([09:20] Sofia).
- Uma secret única por endpoint de webhook, nunca global ([09:21] Sofia). A tabela de configuração guarda url, secret, `customer_id` e estado ativo ([09:21] Bruno, confirmado por Sofia).
- A secret é gerada pela plataforma e devolvida na criação ([09:31] Marcos).
- Rotação: o cliente pede nova secret por endpoint da API; a antiga continua válida por 24 horas em paralelo e depois deixa de valer ([09:21] Sofia).
- Sofia pediu ao menos dois dias úteis para revisar o código de segurança (HMAC e geração de secret) antes do deploy ([09:46] Sofia).

Fora deste ADR por decisão dos próprios falantes: https obrigatório é "só uma validação no schema Zod" ([09:23] Sofia) e o limite de 64KB é requisito não funcional ([09:24] Larissa).

## Alternativas Consideradas

1. **Secret global da plataforma.** Rejeitada: "se vaza uma, vaza tudo" ([09:21] Sofia).
2. **Rotação com corte imediato, sem período de convivência** (plausível; não discutida como opção, mas implícita no motivo do grace period). A reunião escolheu 24h em paralelo para o cliente "ter tempo de migrar os sistemas dele" ([09:21] Sofia).

## Consequências

### Positivas
- Cliente consegue autenticar origem e integridade com biblioteca padrão: "todo cliente sério tem biblioteca pra isso" ([09:20] Sofia).
- Vazamento de uma secret fica restrito a um endpoint.
- Cliente ganha 24h com as duas secrets válidas para migrar seus sistemas ([09:21] Sofia).

### Negativas
- A plataforma precisa guardar secrets, gerá-las e rotacioná-las: mais superfície a proteger e mais um endpoint na API.
- Durante as 24h existem duas secrets válidas por endpoint; a complexidade fica no lado da plataforma.
- O logger atual não redige `secret` nem `signature`: `src/shared/logger/index.ts` mascara só `authorization`, `cookie`, `*.password`, `*.passwordHash`, `*.token` e `*.accessToken`. A reunião não tratou disso.

Trade-off: segurança e isolamento por cliente em troca de gestão de secrets (armazenar, rotacionar, conviver com duas válidas) e de revisão de segurança antes do deploy.

**Em aberto (não discutido):** como assinar durante as 24h (duas assinaturas no header ou só a nova); modelagem de armazenamento da secret anterior; método e rota do endpoint de rotação; se a assinatura cobre também `X-Timestamp` (a reunião diz só "sobre o corpo do request").

## Referências

- [09:19] Sofia — necessidade de autenticidade e integridade
- [09:20] Sofia — HMAC e `X-Signature`
- [09:20] Bruno — pergunta do algoritmo
- [09:21] Sofia — secret por endpoint e rotação
- [09:21] Bruno — tabela de configuração
- [09:22] Diego — secret vazada em log
- [09:22] Sofia — decisão
- [09:23] Sofia — https via Zod
- [09:31] Marcos — secret gerada pela plataforma
- [09:46] Sofia — revisão de segurança
- [09:48] Larissa — resumo
- Código: `src/shared/logger/index.ts`, `src/modules/orders/order.schemas.ts` (padrão de schemas Zod)
- ADRs relacionados: [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md)
