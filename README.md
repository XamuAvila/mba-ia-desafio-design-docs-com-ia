# Design docs: Sistema de Webhooks de Notificação de Pedidos

## Sobre o desafio

O repositório traz um Order Management System em Node.js/TypeScript (MySQL via Prisma) e a transcrição de uma reunião em que o time decidiu como avisar clientes, por webhook, quando o status de um pedido muda. Nada além da conversa ficou registrado. Meu trabalho foi transformar a transcrição e o código em PRD, RFC, FDD, ADRs, um Tracker de rastreabilidade e este README, sem alterar o código da aplicação.

A regra que guiou tudo: cada requisito, decisão ou restrição precisa apontar para uma fala (`[hh:mm] Nome`) ou um arquivo do código. O que a reunião não decidiu aparece como em aberto ou marcado como proposto.

[Enunciado original](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia)

## Ferramentas de IA utilizadas

- **Claude Code**: ferramenta principal, usada para ler o código e a transcrição, gerar os documentos e rodar as verificações.
- **Claude Opus**: planejamento e orquestração da sessão principal.
- **Claude Opus, em agente separado com contexto limpo**: revisor independente, somente leitura.
- **Subagentes Claude Sonnet**: extração, escrita dos documentos, correções e execução das verificações.
- **Regras do [ponytail](https://github.com/DietrichGebert/ponytail), nível ultra**: cortar texto de enchimento, nunca seção exigida. Apliquei o texto das regras, sem instalar o plugin.
- **Scripts Node determinísticos, escritos com IA**: conferem seções, contagens, timestamps com falante e caminhos de arquivo. Ficam fora do repositório.

## Workflow adotado

1. **Extração** de decisões, requisitos, restrições, itens descartados, adiados e ambíguos, com `[hh:mm] Nome` e caminho de código.
2. **Verificações escritas antes dos documentos**: a primeira execução falhou em tudo que ainda não existia.
3. **ADRs**, um commit por decisão.
4. **RFC**, depois **FDD**, depois **PRD**.
5. **Tracker**, precedido de uma ressalva no ADR-002 sobre ordenação durante retry.
6. **Revisão independente** dos ADRs, RFC, FDD e PRD: 0 bloqueantes, 12 itens a corrigir e 13 detalhes.
7. **Correções**, em commits separados por documento, e Tracker ressincronizado.
8. **README**.

A interação seguiu um padrão: a sessão principal delegava cada etapa a um subagente com um briefing fechado (fontes permitidas, o que não decidir, formato, verificação vermelha antes e verde depois, um commit). O revisor não recebia o contexto de quem escreveu, e quem corrigia precisava reconferir cada achado na fonte antes de aplicá-lo.

## Prompts customizados

Geração dos ADRs (condensado e traduzido):

```text
Leia primeiro, por completo: o enunciado do desafio, TRANSCRICAO.md e as notas de
extração (fatos pré-verificados com fonte, ambiguidades e lacunas: respeite-as).
Confira você mesmo no código todo caminho e símbolo que citar.

Entrega: 7 ADRs em docs/adrs/ (outbox no MySQL; worker em processo separado com
polling; retry com backoff e DLQ; HMAC-SHA256 com secret por endpoint;
at-least-once com X-Event-Id; reuso dos padrões do projeto; payload em snapshot
na inserção). Formato MADR: Status, Contexto, Decisão, Alternativas Consideradas,
Consequências (Positivas, Negativas e um Trade-off explícito).

Toda afirmação vem da transcrição ou do código: nenhum número novo, nenhuma
tecnologia que não foi discutida. Alternativas são as discutidas na reunião; se
não houver, rotule uma plausível como tal. Lacunas conhecidas continuam "Em
aberto"; não as decida. Retry: escreva "5 tentativas com backoff 1m/5m/30m/2h/12h"
e registre a ambiguidade sobre o primeiro envio contar ou não.

Rode o verificador vermelho antes e verde depois. Um commit por ADR.
```

Revisão independente (condensado e traduzido):

```text
Você é um revisor independente e cético, com contexto limpo. SOMENTE LEITURA.
Verifique documento por documento e reporte cada achado com trecho exato,
localização e evidência:

1) Alucinações: requisito, decisão, número, tecnologia, nome ou data sem origem
   na transcrição ou no código; fala atribuída à pessoa errada; item descartado
   escrito como requisito (síncrono, Redis Streams, trigger, retry indefinido,
   3 tentativas, secret global, exactly-once, email, rate limiting, dashboard).
2) Itens dados como decididos que a reunião deixou em aberto, e propostas sem a
   marca "proposto".
3) Todo caminho, classe, função e código citado existe com esse nome e
   comportamento.
4) Cada critério de aceite.
5) Conteúdo duplicado entre documentos.
6) Inconsistências entre documentos.

Saída em BLOCKER / SHOULD-FIX / NIT, com correção concreta.
```

## Iterações e ajustes

Foram **4 ciclos principais**: geração (ADRs, RFC, FDD, PRD), cruzamento de fontes ao montar o Tracker, revisão independente seguida de correções e uma conferência contra os critérios de aceite. A verificação automática passava enquanto parte dos erros abaixo ainda existia: ela confere forma e existência, não se a fala sustenta a frase.

Pegos pelo próprio agente, antes do commit:

- **Fala atribuída a quem não disse.** O ADR-001 punha "overengineering" na boca de Larissa e Diego. Só Diego disse ([09:07]); Larissa falou em "mais infra".
- **Invenção no ADR-005.** O header `X-Request-Id` do request logger foi apresentado como "precedente", junto da frase "evento nunca é descartado por medo de duplicar". Nada disso está na transcrição; ambos saíram.

Pegos depois:

- **Ordenação sem considerar o retry.** O ADR-002 garantia ordem por `order_id` com um único worker, mas um evento em backoff pode ser ultrapassado por um posterior. O cruzamento de [09:12] Diego com [09:17] Larissa virou questão em aberto no RFC e ressalva no ADR.
- **Fonte incompleta.** O PRD-NFR-01 (latência abaixo de 10 s, verificação a cada 2 s) citava só [09:10] Larissa, que sustenta apenas os 2 s. Os 10 s são de [09:02] Marcos.
- **Questões em aberto que a reunião não levantou.** O RFC misturava lacunas criadas na revisão com pontos da reunião e omitia adiados reais ([09:13] vários workers; [09:37] roles e email). Cada questão agora declara a origem.
- **Arquivos inexistentes citados como existentes.** `src/worker.ts` e `src/modules/webhooks` passaram a ser marcados como "(novo, a criar)".
- **Erro sobre o código.** O ADR-006 dizia que `WEBHOOK_INVALID_URL` exigia uma subclasse de erro. `BadRequestError`, em `src/shared/errors/http-errors.ts`, já aceita código próprio com status 400. O engano nasceu na extração e foi copiado para o ADR.
- **Requisito sem fonte.** O FDD mandava não seguir redirects; ninguém disse isso. Removido. Códigos `WEBHOOK_*` que a reunião não citou passaram a ser marcados como propostos.
- **Conferência contra os critérios de aceite.** Sobraram uma referência a um texto que já não estava no ADR-003, um link do ADR-001 para a seção errada, contratos sem o exemplo completo de request e itens sem ID, fora do Tracker. Todos foram corrigidos.

## Como navegar a entrega

Ordem sugerida:

1. [`docs/PRD.md`](docs/PRD.md): problema, escopo, requisitos e métricas.
2. [`docs/RFC.md`](docs/RFC.md): proposta, alternativas e questões em aberto.
3. [`docs/adrs/`](docs/adrs/README.md): índice das 7 decisões.
4. [`docs/FDD.md`](docs/FDD.md): fluxos, contratos HTTP, erros e integração com o código.
5. [`docs/TRACKER.md`](docs/TRACKER.md): origem de cada item.

[`TRANSCRICAO.md`](TRANSCRICAO.md) é a fonte primária.

Os itens têm ID estável (`PRD-FR-*`, `RFC-QA-*`, `FDD-CONTRATO-*`, `ADR-001`...). Para saber de onde veio algo, procure o ID no Tracker: a linha traz `Fonte` (`TRANSCRICAO` ou `CODIGO`) e `Localização` (`[hh:mm] Nome` ou caminho do arquivo).
