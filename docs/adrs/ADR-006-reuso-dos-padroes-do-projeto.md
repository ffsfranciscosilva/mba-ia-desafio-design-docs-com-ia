# ADR-006 — Reuso dos padrões existentes do projeto no módulo de webhooks

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (quinta-feira, 09:00)

## Contexto

A codebase tem convenções claras: cada domínio é um módulo em `src/modules/` com controller, service, repository, routes e schemas; erros derivam de `AppError`; o logger é Pino; há um middleware de erro centralizado; a validação usa Zod; as chaves primárias são UUID. A feature de webhooks precisa se encaixar sem introduzir um segundo estilo.

## Decisão

Reuso máximo do que já existe:

- **Módulo** `src/modules/webhooks`, com controller, service, repository, routes e schemas, como `src/modules/orders` e os demais.
- **Entry-point do worker** `src/worker.ts`, com a lógica em `webhook.worker.ts` ou `webhook.processor.ts` dentro do módulo (nome não fechado na reunião). Ver [ADR-002](ADR-002-worker-separado-com-polling.md).
- **Erros** com `AppError` e classes específicas, com prefixo `WEBHOOK_` nos códigos, por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` (exemplos citados na reunião, seguidos de "etc"). Seguem o padrão de `src/shared/errors/http-errors.ts`.
- **Middleware de erro** `src/middlewares/error.middleware.ts`, sem alterações: já trata `AppError`, Zod e Prisma.
- **Logger** Pino, sem nenhuma biblioteca nova.
- **Validação** com schemas Zod, no padrão dos módulos existentes.
- **Autorização** com `authenticate` e `requireRole` de `src/middlewares/auth.middleware.ts`.
- **Chaves primárias UUID** nas novas tabelas, como no resto do projeto.
- **Integração no pedido** por uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o client da transação corrente, chamada de dentro de `OrderService.changeStatus`, sem injetar um repository inteiro no `OrderService`.
- **PrismaClient** próprio no processo do worker, com a mesma `DATABASE_URL`.

## Alternativas Consideradas

- **Introduzir novas bibliotecas ou novos padrões** (logger, tratamento de erros ou camada de fila próprios). Rejeitada na decisão de "reuso máximo".
- **Injetar um repository de webhook no `OrderService`.** Rejeitada em favor de uma função que recebe o `tx` ([09:41] Bruno e Diego).

## Consequências

### Positivas
- Menor curva de aprendizado: quem conhece os outros módulos entende este.
- Sem dependências novas e sem mudança no middleware de erro.
- A integração com `changeStatus` fica pequena e dentro da transação existente.

### Negativas
- O `OrderService` passa a depender de uma função do módulo de webhooks, criando acoplamento entre os dois módulos.
- O worker não reaproveita o `PrismaClient` da API, pois roda em outro processo.
- Não há código de métricas ou tracing no projeto, só Pino; qualquer observabilidade além de logs não está coberta por este reuso e não foi discutida na reunião.

## Referências

- Transcrição: [09:27] Bruno, [09:28] Bruno, [09:29] Larissa e Bruno, [09:30] Bruno e Larissa, [09:36] Larissa, [09:40] Bruno, [09:41] Bruno e Diego, [09:51] Larissa.
- Código: `src/modules/orders/` (estrutura de módulo), `src/modules/orders/order.service.ts` (`changeStatus`), `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/server.ts`.
