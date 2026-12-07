# Tracker de Rastreabilidade

Mapeia cada item registrado em PRD, RFC, FDD e ADRs à sua origem na `TRANSCRICAO.md` ou no código. A coluna **Tipo** distingue o que foi decidido na reunião do que é proposta: itens de tipo "Proposta" não foram decididos na reunião, e a linha aponta o ponto da transcrição (ou do código) que os motiva.

Convenções: `[hh:mm] Nome` é o timestamp e o falante em `TRANSCRICAO.md`; para `CODIGO`, o caminho do arquivo. Quando um item aparece em mais de uma fala, a localização é a principal.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001-DEC | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Decisão | Padrão outbox no MySQL existente, inserido na mesma transação da mudança de status | `TRANSCRICAO` | [09:06] Diego |
| ADR-001-CTX | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Restrição | Mudança de status já é transação pesada (orders, histórico, estoque); HTTP no meio travaria outros pedidos | `TRANSCRICAO` | [09:04] Bruno |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Alternativa | Chamada HTTP síncrona no service de orders rejeitada (rollback por cliente fora do ar é inviável) | `TRANSCRICAO` | [09:04] Bruno |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Alternativa | Redis Streams ou similar rejeitado: exigiria mais infraestrutura | `TRANSCRICAO` | [09:07] Larissa |
| ADR-001-ALT-03 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Alternativa | Redis Cluster rejeitado como overengineering para time pequeno | `TRANSCRICAO` | [09:07] Diego |
| ADR-001-DEC-02 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Decisão | Índices em status (pendente, processando, falhou, entregue) e created_at; worker lê só pendentes em lote pequeno | `TRANSCRICAO` | [09:08] Diego |
| ADR-001-DEC-03 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Decisão | Filtro por status na inserção: se nenhum webhook quer o status, não insere a linha | `TRANSCRICAO` | [09:34] Bruno |
| ADR-001-NEG | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Trade-off | Tabela cresce; arquivamento (~30 dias) fora do escopo da feature | `TRANSCRICAO` | [09:08] Diego |
| ADR-001-COD | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Referência de código | Ponto de integração: transação de changeStatus em OrderService | `CODIGO` | `src/modules/orders/order.service.ts` |
| ADR-001-ALT-04 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Alternativa | Trigger no banco para acionar o worker: tratada no ADR-002 (trigger só executa SQL) | `TRANSCRICAO` | [09:09] Diego |
| ADR-001-NEG-02 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Trade-off | changeStatus ganha uma escrita a mais numa transação que já é pesada | `TRANSCRICAO` | [09:04] Bruno |
| ADR-001-NEG-03 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Trade-off | A latência passa a depender do intervalo de polling | `TRANSCRICAO` | [09:10] Larissa |
| ADR-002-DEC-01 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Decisão | Worker em polling a cada 2 segundos, buscando pendentes mais antigos | `TRANSCRICAO` | [09:09] Diego |
| ADR-002-DEC-02 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Decisão | Worker como processo separado da API (src/worker.ts + npm run worker) | `TRANSCRICAO` | [09:11] Larissa |
| ADR-002-DEC-03 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Decisão | Mesmo banco e mesma DATABASE_URL, PrismaClient próprio no worker | `TRANSCRICAO` | [09:30] Bruno |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Alternativa | Trigger/listener no banco rejeitado: MySQL não tem NOTIFY/LISTEN, trigger só executa SQL | `TRANSCRICAO` | [09:09] Diego |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Alternativa | Worker dentro da API rejeitado: reinício da API perde o worker | `TRANSCRICAO` | [09:11] Diego |
| ADR-002-LIM | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Restrição | Ordenação só por order_id e só com worker único; limitação conhecida documentada | `TRANSCRICAO` | [09:13] Larissa |
| ADR-002-FUT | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Alternativa | Escala futura: particionar por order_id ou lock pessimista (não decidido) | `TRANSCRICAO` | [09:13] Diego |
| ADR-002-TRD | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Trade-off | Latência mínima de até 2s no pior caso aceita | `TRANSCRICAO` | [09:10] Larissa |
| ADR-002-NOM | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Questão em aberto | Nome do processador: webhook.worker.ts ou webhook.processor.ts | `TRANSCRICAO` | [09:28] Bruno |
| ADR-002-COD | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Referência de código | Entry-point existente usada como modelo do worker | `CODIGO` | `src/server.ts` |
| ADR-002-ALT-03 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Alternativa | Múltiplos workers em paralelo: fora do escopo; opções futuras particionar por order_id ou lock pessimista | `TRANSCRICAO` | [09:13] Diego |
| ADR-002-NEG-02 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Trade-off | Consultas periódicas ao banco mesmo sem eventos (polling) | `TRANSCRICAO` | [09:09] Diego |
| ADR-002-NEG-03 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Trade-off | Um novo processo precisa ser implantado e monitorado | `TRANSCRICAO` | [09:11] Diego |
| ADR-002-NEG-04 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Trade-off | Ordenação garantida apenas por order_id e apenas com um worker | `TRANSCRICAO` | [09:13] Larissa |
| ADR-002-NEG-05 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Trade-off | Não definidos na reunião: tamanho do lote e recuperação de linha em processando após queda | `TRANSCRICAO` | [09:08] Diego |
| ADR-003-DEC-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Backoff exponencial com 5 tentativas de reenvio: 1m, 5m, 30m, 2h, 12h | `TRANSCRICAO` | [09:17] Larissa |
| ADR-003-DEC-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Esgotadas as tentativas, evento vai para DLQ em tabela webhook_dead_letter (payload, motivo, timestamp) | `TRANSCRICAO` | [09:18] Diego |
| ADR-003-DEC-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Replay manual por POST /admin/webhooks/dead-letter/:id/replay, recolocando na outbox como pendente | `TRANSCRICAO` | [09:18] Diego |
| ADR-003-DEC-04 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Replay exige role ADMIN, reutiliza requireRole e registra em log quem executou | `TRANSCRICAO` | [09:36] Sofia |
| ADR-003-DEC-05 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Timeout de 10s por chamada HTTP; estouro conta como falha com retry | `TRANSCRICAO` | [09:42] Diego |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa | Retry indefinido rejeitado: evento ficaria pendurado se o cliente sumisse | `TRANSCRICAO` | [09:15] Diego |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa | 3 tentativas rejeitado: pouco para indisponibilidades como a de 2 horas | `TRANSCRICAO` | [09:16] Diego |
| ADR-003-ALT-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa | Marcar como failed na própria outbox rejeitado em favor de tabela separada | `TRANSCRICAO` | [09:18] Diego |
| ADR-003-INT | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Restrição | Interpretação: 5 tentativas = envio inicial + 5 reenvios, pois os intervalos somam 14h36m; a reunião também diz "total 5 tentativas" [09:48]; a confirmar | `TRANSCRICAO` | [09:17] Diego |
| ADR-003-OOS | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Fora de escopo | E-mail ao cliente após falhas fora desta fase | `TRANSCRICAO` | [09:37] Larissa |
| ADR-003-COD | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Referência de código | requireRole existente reaproveitado no replay | `CODIGO` | `src/middlewares/auth.middleware.ts` |
| ADR-003-ALT-04 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa | Reprocessamento automático da DLQ: alternativa plausível, não discutida; a reunião adotou replay manual por endpoint admin | `TRANSCRICAO` | [09:18] Diego |
| ADR-003-ALT-05 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa | Aviso por e-mail ao cliente após falhas repetidas: fora desta fase | `TRANSCRICAO` | [09:37] Larissa |
| ADR-003-NEG-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Trade-off | Cliente fora do ar por mais de cerca de 15 horas perde a entrega automática e depende de replay manual | `TRANSCRICAO` | [09:17] Marcos |
| ADR-003-NEG-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Trade-off | Mais tabelas e mais endpoints a manter (DLQ e replay) | `TRANSCRICAO` | [09:18] Diego |
| ADR-003-NEG-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Trade-off | Não definidos na reunião: jitter e fórmula dos intervalos além da lista fixa; contagem de tentativas é interpretação | `TRANSCRICAO` | [09:17] Diego |
| ADR-003-NEG-04 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Trade-off | Janela descrita como "12 ou 24 horas" em [09:15] e "quase 15 horas" em [09:17]; adota-se a progressão de [09:17] | `TRANSCRICAO` | [09:15] Diego |
| ADR-004-DEC-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256 sobre o corpo do request, assinatura em X-Signature | `TRANSCRICAO` | [09:22] Sofia |
| ADR-004-DEC-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Secret única por endpoint de webhook, não global | `TRANSCRICAO` | [09:21] Sofia |
| ADR-004-DEC-03 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Rotação de secret pela API com grace period de 24h para a antiga | `TRANSCRICAO` | [09:21] Sofia |
| ADR-004-CTX | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Restrição | Já houve cliente que vazou secret em log de aplicação | `TRANSCRICAO` | [09:22] Diego |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa | Secret global da plataforma rejeitada: vazar uma vaza tudo | `TRANSCRICAO` | [09:21] Sofia |
| ADR-004-REV | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Restrição | Revisão de segurança (HMAC e geração de secret) com ao menos 2 dias úteis antes do deploy | `TRANSCRICAO` | [09:46] Sofia |
| ADR-004-CFG | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Configuração do webhook guarda url, secret, customer_id e estado ativo | `TRANSCRICAO` | [09:21] Bruno |
| ADR-004-ALT-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa | Secret sem rotação: rejeitada, a rotação foi exigida | `TRANSCRICAO` | [09:21] Sofia |
| ADR-004-ALT-03 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa | Rotação com corte imediato da secret antiga: rejeitada, o cliente precisa de tempo para migrar | `TRANSCRICAO` | [09:21] Sofia |
| ADR-004-ALT-04 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Alternativa | Sem assinatura: alternativa plausível, não discutida; não atenderia autenticidade e integridade pedidas | `TRANSCRICAO` | [09:19] Sofia |
| ADR-004-NEG-01 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Durante o grace period o sistema mantém duas secrets válidas para o mesmo endpoint | `TRANSCRICAO` | [09:21] Sofia |
| ADR-004-NEG-02 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Não definidos na reunião: formato de X-Signature, timestamp no conteúdo assinado, secret em repouso, assinatura no grace period | `TRANSCRICAO` | [09:20] Sofia |
| ADR-004-NEG-03 | `docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Geração de secret e HMAC exigem revisão de segurança, com 2 dias úteis reservados | `TRANSCRICAO` | [09:46] Sofia |
| ADR-005-DEC-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Garantia at-least-once; cliente pode receber o evento mais de uma vez | `TRANSCRICAO` | [09:24] Diego |
| ADR-005-DEC-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | X-Event-Id: UUID gerado na entrada do evento na outbox; cliente deduplica | `TRANSCRICAO` | [09:25] Diego |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa | Exactly-once rejeitado: coordenação dos dois lados e muito mais complexo | `TRANSCRICAO` | [09:25] Diego |
| ADR-005-TRD | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Responsabilidade de deduplicar passa ao cliente (padrão Stripe e GitHub) | `TRANSCRICAO` | [09:25] Sofia |
| ADR-005-DOC | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Restrição | Produto documentará o comportamento de forma destacada no portal de desenvolvedores | `TRANSCRICAO` | [09:26] Marcos |
| ADR-005-ALT-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa | Deduplicação feita pela plataforma: alternativa plausível; a reunião transferiu a responsabilidade ao cliente | `TRANSCRICAO` | [09:25] Diego |
| ADR-005-NEG-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Entregas duplicadas são esperadas e precisam ser comunicadas na documentação | `TRANSCRICAO` | [09:26] Marcos |
| ADR-005-NEG-03 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Sem garantia de ordenação global | `TRANSCRICAO` | [09:14] Marcos |
| ADR-006-DEC-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Módulo src/modules/webhooks com controller, service, repository, routes e schemas | `TRANSCRICAO` | [09:27] Bruno |
| ADR-006-DEC-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Erros com AppError e códigos prefixados WEBHOOK_ | `TRANSCRICAO` | [09:29] Larissa |
| ADR-006-DEC-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso de Pino, error middleware e schemas Zod, sem bibliotecas novas | `TRANSCRICAO` | [09:29] Bruno |
| ADR-006-DEC-04 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso máximo do que existe: AppError, Pino, error middleware, módulos, Zod, códigos de erro | `TRANSCRICAO` | [09:30] Larissa |
| ADR-006-DEC-05 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | publishWebhookEvent(tx, order, fromStatus, toStatus) em vez de injetar repository no OrderService | `TRANSCRICAO` | [09:41] Bruno |
| ADR-006-DEC-06 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Chaves primárias UUID nas novas tabelas, seguindo o projeto | `TRANSCRICAO` | [09:51] Larissa |
| ADR-006-COD-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Referência de código | Padrão de classes de erro com código fixo (InsufficientStockError etc.) | `CODIGO` | `src/shared/errors/http-errors.ts` |
| ADR-006-COD-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Referência de código | Error middleware centralizado já trata AppError, Zod e Prisma | `CODIGO` | `src/middlewares/error.middleware.ts` |
| ADR-006-COD-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Referência de código | Estrutura de módulo a seguir (controller, service, repository, routes, schemas) | `CODIGO` | `src/modules/orders/order.service.ts` |
| ADR-006-NEG | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Trade-off | OrderService passa a depender de função do módulo de webhooks (acoplamento) em vez de receber repository injetado | `TRANSCRICAO` | [09:41] Bruno |
| ADR-006-NEG-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Trade-off | Projeto só tem Pino: sem métricas ou tracing, observabilidade além de logs fica sem cobertura | `CODIGO` | `src/shared/logger/index.ts` |
| ADR-006-ALT-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa | Introduzir novas bibliotecas ou padrões (logger, erros, fila): rejeitada na decisão de reuso máximo | `TRANSCRICAO` | [09:30] Larissa |
| ADR-006-ALT-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa | Injetar um repository de webhook no OrderService: rejeitada em favor de função que recebe o tx | `TRANSCRICAO` | [09:41] Diego |
| ADR-007-DEC | `docs/adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md` | Decisão | Outbox guarda payload já renderizado (snapshot) na inserção | `TRANSCRICAO` | [09:52] Larissa |
| ADR-007-ALT | `docs/adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md` | Alternativa | Guardar só order_id e renderizar no envio rejeitado: estado pode mudar depois | `TRANSCRICAO` | [09:52] Larissa |
| ADR-007-CTX | `docs/adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md` | Contexto | Dúvida levantada: payload renderizado ou order_id com render no envio | `TRANSCRICAO` | [09:51] Bruno |
| ADR-007-PAY | `docs/adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md` | Decisão | Conteúdo do payload enxuto, sem items | `TRANSCRICAO` | [09:43] Diego |
| ADR-007-NEG-01 | `docs/adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md` | Trade-off | Linhas da outbox maiores por guardar o payload renderizado | `TRANSCRICAO` | [09:52] Larissa |
| ADR-007-NEG-02 | `docs/adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md` | Trade-off | Payload montado dentro da transação de changeStatus soma trabalho a ela | `TRANSCRICAO` | [09:41] Bruno |
| ADR-007-NEG-03 | `docs/adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md` | Trade-off | Correção posterior no formato do payload não alcança eventos já gravados | `TRANSCRICAO` | [09:52] Larissa |
| RFC-META-01 | `docs/RFC.md` | Proposta | Revisores listados são os participantes da reunião (escolha do autor; Larissa convoca Bruno e Diego para revisar o design) | `TRANSCRICAO` | [09:50] Larissa |
| RFC-META-02 | `docs/RFC.md` | Restrição | Larissa abre o doc de design e marca sessão de revisão com Bruno e Diego | `TRANSCRICAO` | [09:50] Larissa |
| RFC-CTX-01 | `docs/RFC.md` | Contexto | Três clientes B2B (Atlas, MaxDistribuição, Nova Cargo) pedem notificação; hoje consultam GET /orders | `TRANSCRICAO` | [09:00] Marcos |
| RFC-CTX-02 | `docs/RFC.md` | Contexto | "Tempo real" para o cliente é abaixo de 10 segundos | `TRANSCRICAO` | [09:02] Marcos |
| RFC-CTX-03 | `docs/RFC.md` | Restrição | Escopo somente de saída (outbound) | `TRANSCRICAO` | [09:02] Marcos |
| RFC-CTX-04 | `docs/RFC.md` | Contexto | changeStatus já roda em transação única (orders, histórico, estoque) | `CODIGO` | `src/modules/orders/order.service.ts` |
| RFC-PROP-01 | `docs/RFC.md` | Decisão | Visão geral: outbox + worker em polling + HMAC + retry/DLQ + at-least-once | `TRANSCRICAO` | [09:48] Larissa |
| RFC-PROP-02 | `docs/RFC.md` | Requisito Funcional | Superfície ao cliente: CRUD de webhooks com lista de status e customer_id no body ou path | `TRANSCRICAO` | [09:32] Larissa |
| RFC-PROP-03 | `docs/RFC.md` | Requisito Funcional | GET /webhooks/:id/deliveries com as últimas 100 entregas | `TRANSCRICAO` | [09:34] Marcos |
| RFC-PROP-04 | `docs/RFC.md` | Requisito Funcional | Rotação de secret pela API | `TRANSCRICAO` | [09:21] Sofia |
| RFC-PROP-05 | `docs/RFC.md` | Restrição | URL do webhook deve ser HTTPS | `TRANSCRICAO` | [09:23] Sofia |
| RFC-ESC-01 | `docs/RFC.md` | Fora de escopo | E-mail em falha, dashboard, arquivamento, multi-worker, exactly-once, inbound listados como fora do escopo | `TRANSCRICAO` | [09:37] Larissa |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa | Síncrono no changeStatus descartado: trava mudanças de status de outros pedidos | `TRANSCRICAO` | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa | Redis Streams/Cluster descartado: infra nova para time pequeno | `TRANSCRICAO` | [09:07] Larissa |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa | Trigger/listener no banco descartado: MySQL sem NOTIFY/LISTEN | `TRANSCRICAO` | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa | Retry indefinido ou 3 tentativas descartados | `TRANSCRICAO` | [09:16] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa | Exactly-once descartado em favor de at-least-once | `TRANSCRICAO` | [09:25] Diego |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa | Secret global descartada em favor de secret por endpoint | `TRANSCRICAO` | [09:21] Sofia |
| RFC-Q-01 | `docs/RFC.md` | Questão em aberto | Rate limiting de envio por cliente: observar e decidir depois | `TRANSCRICAO` | [09:39] Larissa |
| RFC-Q-02 | `docs/RFC.md` | Questão em aberto | Ordenação e escala com múltiplos workers sem decisão | `TRANSCRICAO` | [09:13] Diego |
| RFC-Q-03 | `docs/RFC.md` | Questão em aberto | Arquivamento de eventos entregues (~30 dias) fora do escopo; quando e como indefinido | `TRANSCRICAO` | [09:08] Diego |
| RFC-Q-04 | `docs/RFC.md` | Questão em aberto | Aviso por e-mail ao cliente adiado para próxima fase | `TRANSCRICAO` | [09:37] Larissa |
| RFC-Q-05 | `docs/RFC.md` | Questão em aberto | Nome do arquivo do processador (worker.ts ou processor.ts) | `TRANSCRICAO` | [09:28] Bruno |
| RFC-Q-06 | `docs/RFC.md` | Questão em aberto | Endurecimento futuro das permissões do CRUD | `TRANSCRICAO` | [09:37] Sofia |
| RFC-Q-07 | `docs/RFC.md` | Questão em aberto | Lacuna: OrderService.create grava PENDING sem passar por changeStatus; evento inicial indefinido | `CODIGO` | `src/modules/orders/order.service.ts` |
| RFC-Q-08 | `docs/RFC.md` | Questão em aberto | Lacuna: formato de X-Signature e guarda da secret não definidos (reunião diz só "sobre o corpo") | `TRANSCRICAO` | [09:22] Sofia |
| RFC-Q-09 | `docs/RFC.md` | Questão em aberto | Lacuna: recuperação de evento em processando e tamanho do lote ("batch pequeno") | `TRANSCRICAO` | [09:08] Diego |
| RFC-Q-10 | `docs/RFC.md` | Questão em aberto | Lacuna: observabilidade; projeto só tem Pino | `CODIGO` | `src/shared/logger/index.ts` |
| RFC-IMP-01 | `docs/RFC.md` | Requisito Funcional | changeStatus chama publishWebhookEvent dentro da transação; falha na outbox desfaz tudo | `TRANSCRICAO` | [09:40] Bruno |
| RFC-REV-01 | `docs/RFC.md` | Restrição | Revisão de segurança de 2 dias úteis antes do deploy | `TRANSCRICAO` | [09:46] Sofia |
| RFC-Q-11 | `docs/RFC.md` | Questão em aberto | Lacuna: contagem de "5 tentativas" (5 envios no total ou envio inicial + 5 reenvios); precisa de confirmação de Larissa e Diego | `TRANSCRICAO` | [09:48] Larissa |
| RFC-RISK-01 | `docs/RFC.md` | Risco | Prazo: Atlas quer fim de novembro; estimativa de 3 sprints | `TRANSCRICAO` | [09:45] Marcos |
| RFC-RISK-02 | `docs/RFC.md` | Risco | Latência: polling de 2s aceito contra o limite de 10s | `TRANSCRICAO` | [09:10] Larissa |
| RFC-RISK-03 | `docs/RFC.md` | Risco | Transação do changeStatus fica mais pesada (uma escrita a mais) | `TRANSCRICAO` | [09:04] Bruno |
| RFC-RISK-04 | `docs/RFC.md` | Risco | Entregas duplicadas esperadas; documentar no portal | `TRANSCRICAO` | [09:26] Marcos |
| RFC-RISK-05 | `docs/RFC.md` | Risco | Perda de ordenação ao escalar workers; limitação documentada | `TRANSCRICAO` | [09:13] Larissa |
| RFC-RISK-06 | `docs/RFC.md` | Risco | Vazamento de secret por cliente; secret por endpoint e rotação | `TRANSCRICAO` | [09:22] Diego |
| RFC-RISK-07 | `docs/RFC.md` | Risco | Crescimento da outbox sem arquivamento; índices em status e created_at | `TRANSCRICAO` | [09:08] Diego |
| RFC-RISK-08 | `docs/RFC.md` | Risco | Replay indevido da DLQ; ADMIN e log de quem executou | `TRANSCRICAO` | [09:36] Sofia |
| RFC-RISK-09 | `docs/RFC.md` | Risco | Bloqueio entre clientes: envio sequencial com timeout de 10s pode atrasar outros clientes (não definido na reunião) | `TRANSCRICAO` | [09:42] Diego |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook com URL e lista de status; secret gerada e devolvida | `TRANSCRICAO` | [09:31] Marcos |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Editar webhook (PATCH) | `TRANSCRICAO` | [09:33] Bruno |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Remover webhook (DELETE) | `TRANSCRICAO` | [09:33] Bruno |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Listar webhooks de um customer | `TRANSCRICAO` | [09:33] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Webhook escolhe os status que quer ouvir; filtro aplicado na inserção | `TRANSCRICAO` | [09:33] Marcos |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Mudança de status gera evento order.status_changed com dados básicos do pedido, sem items | `TRANSCRICAO` | [09:43] Diego |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Notificação assinada com HMAC-SHA256 e secret única por webhook | `TRANSCRICAO` | [09:22] Sofia |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Troca de secret pela API, antiga válida por 24h | `TRANSCRICAO` | [09:21] Sofia |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Retry com intervalos crescentes 1m/5m/30m/2h/12h; leitura de "5 tentativas" como envio inicial + 5 reenvios a confirmar (RFC-Q-11) | `TRANSCRICAO` | [09:17] Larissa |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Esgotadas as tentativas, notificação guardada com conteúdo, motivo e horário | `TRANSCRICAO` | [09:18] Diego |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Replay por administrador, com registro de quem o fez; apenas ADMIN | `TRANSCRICAO` | [09:36] Sofia |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Consulta das últimas 100 entregas com sucesso/falha, payload, resposta e tempo | `TRANSCRICAO` | [09:34] Marcos |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Identificador único por evento (X-Event-Id) para o cliente ignorar repetições | `TRANSCRICAO` | [09:25] Diego |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Mudança de status e registro do evento atômicos | `TRANSCRICAO` | [09:40] Bruno |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | CRUD aberto a qualquer role autenticada; customer_id vem do body ou path, não do JWT | `TRANSCRICAO` | [09:32] Larissa |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Latência abaixo de 10s no caso normal; polling de 2s aceito | `TRANSCRICAO` | [09:02] Marcos |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Isolamento: lentidão de cliente não afeta mudança de status | `TRANSCRICAO` | [09:04] Bruno |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Somente URLs HTTPS | `TRANSCRICAO` | [09:23] Sofia |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Secret por webhook; vazamento de uma não compromete as outras | `TRANSCRICAO` | [09:21] Sofia |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Payload de até 64 KB; acima disso erro, sem truncar | `TRANSCRICAO` | [09:24] Larissa |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Garantia at-least-once; cliente deduplica | `TRANSCRICAO` | [09:24] Diego |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | Ordenação só por pedido com worker único; sem ordenação global | `TRANSCRICAO` | [09:13] Larissa |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Timeout de 10s por envio | `TRANSCRICAO` | [09:42] Diego |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Auditoria do replay (quem executou) | `TRANSCRICAO` | [09:36] Sofia |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Sem infraestrutura nova além do MySQL | `TRANSCRICAO` | [09:07] Diego |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | Seguir padrões do sistema (módulos, erros, logs, validação) | `TRANSCRICAO` | [09:30] Larissa |
| PRD-NFR-12 | `docs/PRD.md` | Requisito Não Funcional | Revisão de segurança com 2 dias úteis antes do deploy | `TRANSCRICAO` | [09:46] Sofia |
| PRD-OBJ-01 | `docs/PRD.md` | Objetivo | Notificar em menos de 10 segundos (meta quantitativa) | `TRANSCRICAO` | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Objetivo | Atender os 3 clientes que fizeram o pedido (meta derivada do pedido formal) | `TRANSCRICAO` | [09:00] Marcos |
| PRD-OBJ-03 | `docs/PRD.md` | Objetivo | Entrega no fim de novembro, em 3 sprints com revisão de segurança | `TRANSCRICAO` | [09:46] Larissa |
| PRD-OBJ-04 | `docs/PRD.md` | Objetivo | Zero mudanças de status sem evento correspondente (meta derivada da regra de atomicidade) | `TRANSCRICAO` | [09:40] Bruno |
| PRD-PROB | `docs/PRD.md` | Contexto | Clientes consultam GET /orders repetidamente; integração lenta e cara | `TRANSCRICAO` | [09:00] Marcos |
| PRD-MOT | `docs/PRD.md` | Contexto | Atlas pode migrar para concorrente se não entregue até o fim do trimestre | `TRANSCRICAO` | [09:00] Marcos |
| PRD-CEN-01 | `docs/PRD.md` | Cenário | Usuários que representam o cliente cadastram webhooks pela API com JWT do sistema | `TRANSCRICAO` | [09:32] Marcos |
| PRD-CEN-02 | `docs/PRD.md` | Cenário | Produto documenta a integração no portal de desenvolvedores | `TRANSCRICAO` | [09:40] Marcos |
| PRD-OOS-01 | `docs/PRD.md` | Fora de escopo | Webhooks de entrada (inbound) | `TRANSCRICAO` | [09:02] Marcos |
| PRD-OOS-02 | `docs/PRD.md` | Fora de escopo | E-mail ao cliente em falha repetida | `TRANSCRICAO` | [09:37] Larissa |
| PRD-OOS-03 | `docs/PRD.md` | Fora de escopo | Rate limiting de envio: observar e decidir depois | `TRANSCRICAO` | [09:39] Larissa |
| PRD-OOS-04 | `docs/PRD.md` | Fora de escopo | Dashboard visual para o cliente | `TRANSCRICAO` | [09:40] Larissa |
| PRD-OOS-05 | `docs/PRD.md` | Fora de escopo | Arquivamento de eventos entregues (~30 dias) | `TRANSCRICAO` | [09:08] Diego |
| PRD-OOS-06 | `docs/PRD.md` | Fora de escopo | Escala com vários workers e ordenação global | `TRANSCRICAO` | [09:13] Larissa |
| PRD-OOS-07 | `docs/PRD.md` | Fora de escopo | Garantia exactly-once | `TRANSCRICAO` | [09:25] Diego |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Revisão de segurança da Sofia agendada antes do deploy | `TRANSCRICAO` | [09:49] Sofia |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Marcos confirma prazo com a Atlas e atualiza os clientes | `TRANSCRICAO` | [09:47] Marcos |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Autenticação JWT e roles ADMIN/OPERATOR existentes | `CODIGO` | `src/middlewares/auth.middleware.ts` |
| PRD-RISK-01 | `docs/PRD.md` | Risco | Prazo apertado: 3 sprints para a data da Atlas | `TRANSCRICAO` | [09:46] Larissa |
| PRD-RISK-02 | `docs/PRD.md` | Risco | Notificações repetidas não tratadas pelo cliente | `TRANSCRICAO` | [09:25] Diego |
| PRD-RISK-03 | `docs/PRD.md` | Risco | Ordem de chegada diferente da ordem das mudanças | `TRANSCRICAO` | [09:13] Larissa |
| PRD-RISK-04 | `docs/PRD.md` | Risco | Vazamento de secret por cliente | `TRANSCRICAO` | [09:22] Diego |
| PRD-RISK-05 | `docs/PRD.md` | Risco | Rajadas de notificações sem rate limiting | `TRANSCRICAO` | [09:38] Diego |
| PRD-RISK-06 | `docs/PRD.md` | Risco | Cliente fora do ar por mais de ~15 horas | `TRANSCRICAO` | [09:17] Marcos |
| PRD-RISK-07 | `docs/PRD.md` | Risco | Tabela de eventos crescendo sem arquivamento | `TRANSCRICAO` | [09:08] Diego |
| PRD-TST | `docs/PRD.md` | Restrição | Testes ponta a ponta incluídos na integração com o order.service | `TRANSCRICAO` | [09:46] Larissa |
| PRD-TRD-01 | `docs/PRD.md` | Trade-off | At-least-once: simples e padrão de mercado, repete notificações | `TRANSCRICAO` | [09:25] Diego |
| PRD-TRD-02 | `docs/PRD.md` | Trade-off | Snapshot do pedido pode ficar defasado em relação ao estado atual, por desenho | `TRANSCRICAO` | [09:52] Larissa |
| PRD-RISK-08 | `docs/PRD.md` | Risco | Cliente lento atrasa outros clientes por envio sequencial (avaliação do autor) | `TRANSCRICAO` | [09:42] Diego |
| PRD-ACE-01 | `docs/PRD.md` | Critério de aceite | Cadastro, edição, listagem e remoção de webhooks com escolha de status; secret devolvida | `TRANSCRICAO` | [09:31] Marcos |
| PRD-ACE-02 | `docs/PRD.md` | Critério de aceite | Mudança de status notifica só os webhooks interessados no status | `TRANSCRICAO` | [09:34] Bruno |
| PRD-ACE-03 | `docs/PRD.md` | Critério de aceite | Notificação chega ao cliente em menos de 10 segundos no caso normal | `TRANSCRICAO` | [09:02] Marcos |
| PRD-ACE-04 | `docs/PRD.md` | Critério de aceite | Cliente valida assinatura com a secret atual e, por 24h após a troca, também com a antiga | `TRANSCRICAO` | [09:21] Sofia |
| PRD-ACE-05 | `docs/PRD.md` | Critério de aceite | Falha gera novas tentativas nos intervalos definidos; esgotadas, notificação fica guardada | `TRANSCRICAO` | [09:17] Larissa |
| PRD-ACE-06 | `docs/PRD.md` | Critério de aceite | Só ADMIN reprocessa notificações guardadas e o registro mostra quem o fez | `TRANSCRICAO` | [09:36] Sofia |
| PRD-ACE-07 | `docs/PRD.md` | Critério de aceite | Cliente vê as últimas 100 entregas de um webhook | `TRANSCRICAO` | [09:34] Marcos |
| PRD-ACE-08 | `docs/PRD.md` | Critério de aceite | Não existe mudança de status sem registro do evento; lentidão de cliente não afeta o status | `TRANSCRICAO` | [09:40] Bruno |
| PRD-ACE-09 | `docs/PRD.md` | Critério de aceite | URLs sem HTTPS são recusadas (e mensagens acima de 64 KB) | `TRANSCRICAO` | [09:23] Sofia |
| PRD-ACE-10 | `docs/PRD.md` | Critério de aceite | Revisão de segurança concluída antes do deploy | `TRANSCRICAO` | [09:46] Sofia |
| PRD-CEN-03 | `docs/PRD.md` | Cenário | Cadastro com escolha dos status a receber | `TRANSCRICAO` | [09:33] Marcos |
| PRD-CEN-04 | `docs/PRD.md` | Cenário | Acompanhamento do pedido em menos de 10 segundos, sem consulta periódica | `TRANSCRICAO` | [09:02] Marcos |
| PRD-CEN-05 | `docs/PRD.md` | Cenário | Cliente fora do ar: reenvios ao longo de cerca de 15 horas antes de desistir | `TRANSCRICAO` | [09:17] Diego |
| PRD-CEN-06 | `docs/PRD.md` | Cenário | Investigação de falha: últimas 100 entregas com resposta e tempo | `TRANSCRICAO` | [09:34] Marcos |
| PRD-CEN-07 | `docs/PRD.md` | Cenário | Troca de secret com 24h de convivência | `TRANSCRICAO` | [09:21] Sofia |
| PRD-CEN-08 | `docs/PRD.md` | Cenário | Reprocessamento de notificação esgotada por administrador | `TRANSCRICAO` | [09:18] Diego |
| PRD-TRD-03 | `docs/PRD.md` | Trade-off | Evento registrado com a mudança de status e enviado por outro processo; espera de até 2s aceita | `TRANSCRICAO` | [09:06] Diego |
| PRD-TRD-04 | `docs/PRD.md` | Trade-off | Cinco reenvios, depois guarda e reprocessamento manual | `TRANSCRICAO` | [09:17] Larissa |
| PRD-TRD-05 | `docs/PRD.md` | Trade-off | Assinatura com secret própria por webhook e troca com convivência de 24h | `TRANSCRICAO` | [09:22] Sofia |
| PRD-TRD-06 | `docs/PRD.md` | Trade-off | Reuso dos padrões do projeto, sem tecnologia nova | `TRANSCRICAO` | [09:30] Larissa |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Sistema de pedidos existente: a notificação depende da mudança de status já implementada | `CODIGO` | `src/modules/orders/order.service.ts` |
| PRD-DEP-05 | `docs/PRD.md` | Dependência | Banco MySQL já em uso; nenhuma infraestrutura nova | `TRANSCRICAO` | [09:07] Diego |
| PRD-DEP-06 | `docs/PRD.md` | Dependência | Clientes B2B implementam receptor HTTPS, validam assinatura e deduplicam por identificador de evento | `TRANSCRICAO` | [09:25] Diego |
| PRD-DEP-07 | `docs/PRD.md` | Dependência | Dashboard visual é projeto separado do frontend e não bloqueia a feature | `TRANSCRICAO` | [09:40] Larissa |
| PRD-DEP-08 | `docs/PRD.md` | Dependência | Produto documenta a duplicidade e a validação de assinatura no portal | `TRANSCRICAO` | [09:26] Marcos |
| FDD-FLX-01 | `docs/FDD.md` | Fluxo | publishWebhookEvent chamado dentro de changeStatus, após o histórico e antes da releitura | `TRANSCRICAO` | [09:41] Bruno |
| FDD-FLX-02 | `docs/FDD.md` | Fluxo | Filtro: só webhooks ativos do customer que incluem o status destino | `TRANSCRICAO` | [09:34] Bruno |
| FDD-FLX-03 | `docs/FDD.md` | Proposta | Uma linha de outbox por par (evento, webhook); X-Event-Id por evento e X-Webhook-Id por endpoint | `TRANSCRICAO` | [09:44] Sofia |
| FDD-FLX-04 | `docs/FDD.md` | Fluxo | Payload acima de 64KB gera erro na inserção | `TRANSCRICAO` | [09:24] Larissa |
| FDD-FLX-05 | `docs/FDD.md` | Fluxo | Falha na inserção da outbox desfaz a transação inteira | `TRANSCRICAO` | [09:40] Bruno |
| FDD-FLX-06 | `docs/FDD.md` | Restrição | OrderService.create não publica evento; só changeStatus recebe o gancho | `CODIGO` | `src/modules/orders/order.service.ts` |
| FDD-WRK-01 | `docs/FDD.md` | Fluxo | Loop do worker a cada 2s, pendentes mais antigos em lote | `TRANSCRICAO` | [09:09] Diego |
| FDD-WRK-02 | `docs/FDD.md` | Fluxo | src/worker.ts modelado em src/server.ts (bootstrap, SIGINT/SIGTERM, disconnect) | `CODIGO` | `src/server.ts` |
| FDD-WRK-03 | `docs/FDD.md` | Proposta | Recuperação de linhas em processando antigas; lote inicial de 20 (valores a confirmar) | `TRANSCRICAO` | [09:08] Diego |
| FDD-WRK-04 | `docs/FDD.md` | Proposta | Sucesso = 2xx, sem seguir redirecionamentos; fetch nativo do Node 20 ou superior | `CODIGO` | `package.json` |
| FDD-WRK-05 | `docs/FDD.md` | Restrição | Ordenação por created_at com worker único; retry pode reordenar entre eventos do mesmo pedido | `TRANSCRICAO` | [09:12] Diego |
| FDD-RTY-01 | `docs/FDD.md` | Fluxo | Tabela de espera: 1m, 5m, 30m, 2h, 12h, depois DLQ | `TRANSCRICAO` | [09:17] Diego |
| FDD-RTY-02 | `docs/FDD.md` | Proposta | Interpretação de 5 tentativas = envio inicial + 5 reenvios, a confirmar (RFC-Q-11); sem jitter | `TRANSCRICAO` | [09:17] Diego |
| FDD-DLQ-01 | `docs/FDD.md` | Fluxo | Falha final: outbox marcada FAILED e linha em webhook_dead_letter em uma transação | `TRANSCRICAO` | [09:18] Diego |
| FDD-DLQ-02 | `docs/FDD.md` | Proposta | Replay reinsere como pendente mantendo o mesmo event_id; registra quem executou | `TRANSCRICAO` | [09:36] Sofia |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | POST /webhooks: cadastra webhook e devolve a secret gerada | `TRANSCRICAO` | [09:31] Marcos |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | GET /webhooks por customer, com resposta paginada no padrão do projeto | `TRANSCRICAO` | [09:33] Bruno |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | PATCH /webhooks/:id para editar url, status e ativo | `TRANSCRICAO` | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs/FDD.md` | Proposta | DELETE /webhooks/:id; remoção lógica proposta | `TRANSCRICAO` | [09:33] Bruno |
| FDD-CONTRATO-05 | `docs/FDD.md` | Proposta | Rotação de secret; caminho POST /webhooks/:id/rotate-secret é proposta (reunião não define) | `TRANSCRICAO` | [09:21] Sofia |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | GET /webhooks/:id/deliveries: últimas 100 entregas | `TRANSCRICAO` | [09:34] Marcos |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | POST /admin/webhooks/dead-letter/:id/replay, ADMIN apenas | `TRANSCRICAO` | [09:35] Diego |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Payload de saída: event_id, event_type, timestamp, order_id, order_number, from_status, to_status, customer_id, total_cents | `TRANSCRICAO` | [09:43] Diego |
| FDD-CONTRATO-09 | `docs/FDD.md` | Contrato | Headers X-Event-Id, X-Signature, X-Timestamp, Content-Type | `TRANSCRICAO` | [09:44] Diego |
| FDD-CONTRATO-10 | `docs/FDD.md` | Contrato | Header X-Webhook-Id com o id do endpoint | `TRANSCRICAO` | [09:44] Sofia |
| FDD-CONTRATO-11 | `docs/FDD.md` | Proposta | Prefixo /api/v1 nas rotas novas, conforme montagem da API | `CODIGO` | `src/routes/index.ts` |
| FDD-CONTRATO-12 | `docs/FDD.md` | Contrato | Formato de erro { error: { code, message, details } } e de lista { data, pagination } | `CODIGO` | `src/shared/http/response.ts` |
| FDD-SIG-01 | `docs/FDD.md` | Proposta | X-Signature em sha256=hex; duas assinaturas na janela de 24h (reunião só define HMAC sobre o corpo) | `TRANSCRICAO` | [09:21] Sofia |
| FDD-MOD-01 | `docs/FDD.md` | Decisão | Tabelas com PK UUID Char(36), snake_case via @@map, campos camelCase | `CODIGO` | `prisma/schema.prisma` |
| FDD-MOD-02 | `docs/FDD.md` | Requisito Funcional | Tabela de configuração: url, secret, customer_id, ativo e lista de status | `TRANSCRICAO` | [09:21] Bruno |
| FDD-MOD-03 | `docs/FDD.md` | Requisito Funcional | Outbox com status pendente/processando/falhou/entregue e índices em status e created_at | `TRANSCRICAO` | [09:08] Diego |
| FDD-MOD-04 | `docs/FDD.md` | Proposta | Tabela webhook_deliveries para o histórico de entregas (reunião só exige o endpoint) | `TRANSCRICAO` | [09:34] Marcos |
| FDD-ERR-01 | `docs/FDD.md` | Erro | WEBHOOK_NOT_FOUND (404) | `TRANSCRICAO` | [09:28] Bruno |
| FDD-ERR-02 | `docs/FDD.md` | Erro | WEBHOOK_INVALID_URL (400), URL não HTTPS | `TRANSCRICAO` | [09:28] Bruno |
| FDD-ERR-03 | `docs/FDD.md` | Proposta | WEBHOOK_SECRET_REQUIRED, código citado na reunião; uso proposto | `TRANSCRICAO` | [09:28] Bruno |
| FDD-ERR-04 | `docs/FDD.md` | Erro | WEBHOOK_PAYLOAD_TOO_LARGE (422), payload acima de 64KB | `TRANSCRICAO` | [09:24] Larissa |
| FDD-ERR-05 | `docs/FDD.md` | Proposta | WEBHOOK_DEAD_LETTER_NOT_FOUND (404): replay de item inexistente; código proposto | `TRANSCRICAO` | [09:35] Diego |
| FDD-ERR-06 | `docs/FDD.md` | Erro | Classes WEBHOOK_* derivam de AppError/ConflictError/UnprocessableEntityError como InsufficientStockError | `CODIGO` | `src/shared/errors/http-errors.ts` |
| FDD-ERR-07 | `docs/FDD.md` | Restrição | Error middleware existente já serializa os erros novos sem alteração | `CODIGO` | `src/middlewares/error.middleware.ts` |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Envio fora da transação e em outro processo isola o cliente | `TRANSCRICAO` | [09:04] Bruno |
| FDD-RES-02 | `docs/FDD.md` | Resiliência | Timeout de 10s por chamada; estouro vira falha | `TRANSCRICAO` | [09:42] Diego |
| FDD-RES-03 | `docs/FDD.md` | Resiliência | Fallback é DLQ com replay manual; e-mail fora do escopo | `TRANSCRICAO` | [09:37] Larissa |
| FDD-OBS-01 | `docs/FDD.md` | Observabilidade | Logs em Pino, eventos snake_case no padrão de server_started | `CODIGO` | `src/server.ts` |
| FDD-OBS-02 | `docs/FDD.md` | Observabilidade | Log de replay com o userId de quem executou | `TRANSCRICAO` | [09:36] Sofia |
| FDD-OBS-03 | `docs/FDD.md` | Proposta | Incluir secret em redactPaths do logger para evitar vazamento em log | `CODIGO` | `src/shared/logger/index.ts` |
| FDD-OBS-04 | `docs/FDD.md` | Proposta | Métricas por consulta ao banco/log e tracing por event_id; projeto não tem biblioteca de métricas | `CODIGO` | `src/shared/logger/index.ts` |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Sem infraestrutura nova; Node 20 ou superior | `CODIGO` | `package.json` |
| FDD-DEP-02 | `docs/FDD.md` | Restrição | Prazo de 3 sprints com revisão de segurança incluída | `TRANSCRICAO` | [09:47] Larissa |
| FDD-ACE-01 | `docs/FDD.md` | Critério de aceite | Latência de entrega abaixo de 10s no caso normal | `TRANSCRICAO` | [09:02] Marcos |
| FDD-ACE-02 | `docs/FDD.md` | Critério de aceite | Replay só ADMIN (403 para OPERATOR) | `TRANSCRICAO` | [09:36] Larissa |
| FDD-ACE-03 | `docs/FDD.md` | Critério de aceite | Testes automatizados no padrão do diretório tests/ | `CODIGO` | `tests/orders.test.ts` |
| FDD-ACE-04 | `docs/FDD.md` | Critério de aceite | Revisão de segurança concluída antes do deploy | `TRANSCRICAO` | [09:49] Sofia |
| FDD-INT-01 | `docs/FDD.md` | Integração | changeStatus estendido com publishWebhookEvent dentro da transação | `CODIGO` | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Status aceitos no filtro vêm do enum OrderStatus; máquina de estados inalterada | `CODIGO` | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | Novos modelos e migration ao lado da init | `CODIGO` | `prisma/schema.prisma` |
| FDD-INT-04 | `docs/FDD.md` | Integração | buildControllers instancia repository, service e controller de webhooks por DI manual | `CODIGO` | `src/app.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | Novo router montado em /webhooks e tipo Controllers ampliado | `CODIGO` | `src/routes/index.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | Classes de erro WEBHOOK_* no padrão de AppError | `CODIGO` | `src/shared/errors/app-error.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | authenticate em todas as rotas e requireRole(ADMIN) no replay | `CODIGO` | `src/middlewares/auth.middleware.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | Schemas Zod passam por validate({ params, query, body }) | `CODIGO` | `src/middlewares/validate.middleware.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | PrismaClient próprio no processo do worker via createPrismaClient | `CODIGO` | `src/config/database.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração | Script worker em package.json ao lado de dev e start | `TRANSCRICAO` | [09:11] Larissa |
| FDD-ERR-08 | `docs/FDD.md` | Proposta | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED (409): replay repetido do mesmo item; código proposto | `TRANSCRICAO` | [09:18] Diego |
| FDD-RISK-01 | `docs/FDD.md` | Risco | changeStatus mais pesado por mais uma escrita e payload gerado dentro da transação | `TRANSCRICAO` | [09:40] Bruno |
| FDD-RISK-02 | `docs/FDD.md` | Risco | Evento duplicado chega ao cliente; X-Event-Id estável e documentação no portal | `TRANSCRICAO` | [09:26] Marcos |
| FDD-RISK-03 | `docs/FDD.md` | Risco | Retry entrega eventos do mesmo pedido fora de ordem; sem garantia global | `TRANSCRICAO` | [09:14] Marcos |
| FDD-RISK-04 | `docs/FDD.md` | Risco | Perda de ordenação ao escalar workers; particionar por order_id ou lock pessimista | `TRANSCRICAO` | [09:13] Diego |
| FDD-RISK-05 | `docs/FDD.md` | Risco | Vazamento de secret; secret por endpoint, rotação 24h, redação em log e revisão de segurança | `TRANSCRICAO` | [09:22] Diego |
| FDD-RISK-06 | `docs/FDD.md` | Proposta | Secret guardada de forma recuperável; cifragem em repouso não definida, ponto para a revisão da Sofia | `TRANSCRICAO` | [09:46] Sofia |
| FDD-RISK-07 | `docs/FDD.md` | Risco | Outbox cresce sem arquivamento; índices em status e created_at | `TRANSCRICAO` | [09:08] Diego |
| FDD-RISK-08 | `docs/FDD.md` | Proposta | Worker cai com evento em PROCESSING; reset de linhas antigas proposto | `TRANSCRICAO` | [09:08] Diego |
| FDD-RISK-09 | `docs/FDD.md` | Risco | Cliente sobrecarregado por rajadas; sem rate limiting, observar e decidir depois | `TRANSCRICAO` | [09:39] Larissa |
| FDD-RISK-10 | `docs/FDD.md` | Proposta | Bloqueio entre clientes por envio sequencial com timeout de 10s; opções propostas (concorrência limitada ou lote menor) | `TRANSCRICAO` | [09:42] Diego |
| FDD-RISK-11 | `docs/FDD.md` | Risco | Prazo apertado para fim de novembro | `TRANSCRICAO` | [09:45] Marcos |
| FDD-RISK-12 | `docs/FDD.md` | Risco | Propostas não validadas (prefixo, rota de rotação, tabela de entregas, assinatura dupla, WEBHOOK_INVALID_URL no service): validar na sessão de revisão | `TRANSCRICAO` | [09:50] Larissa |
| FDD-OBJ-01 | `docs/FDD.md` | Objetivo | Atomicidade: nunca status alterado sem evento, nem evento sem status alterado | `TRANSCRICAO` | [09:40] Bruno |
| FDD-OBJ-02 | `docs/FDD.md` | Objetivo | Entregar o evento em menos de 10s no caso normal, com polling de 2s | `TRANSCRICAO` | [09:02] Marcos |
| FDD-OBJ-03 | `docs/FDD.md` | Objetivo | Isolar a mudança de status da disponibilidade do cliente | `TRANSCRICAO` | [09:04] Bruno |
| FDD-OBJ-04 | `docs/FDD.md` | Objetivo | Garantia at-least-once com identificador único por evento | `TRANSCRICAO` | [09:25] Diego |
| FDD-OBJ-05 | `docs/FDD.md` | Objetivo | Autenticar cada envio com HMAC-SHA256 e secret por endpoint | `TRANSCRICAO` | [09:22] Sofia |
| FDD-OBJ-06 | `docs/FDD.md` | Objetivo | Recuperar-se de indisponibilidades de cerca de 15 horas por retry; depois DLQ e replay | `TRANSCRICAO` | [09:17] Diego |
| FDD-OBJ-07 | `docs/FDD.md` | Objetivo | Módulo no padrão dos existentes, sem infraestrutura nova | `TRANSCRICAO` | [09:30] Larissa |
| FDD-RES-04 | `docs/FDD.md` | Resiliência | Retry: backoff 1m/5m/30m/2h/12h | `TRANSCRICAO` | [09:17] Larissa |
| FDD-RES-05 | `docs/FDD.md` | Resiliência | Falha permanente: DLQ em tabela separada e replay manual por ADMIN | `TRANSCRICAO` | [09:18] Diego |
| FDD-RES-06 | `docs/FDD.md` | Resiliência | Atomicidade: outbox na mesma transação do status | `TRANSCRICAO` | [09:40] Bruno |
| FDD-RES-07 | `docs/FDD.md` | Resiliência | Duplicidade: at-least-once com X-Event-Id estável entre retentativas e replays | `TRANSCRICAO` | [09:25] Diego |
| FDD-RES-08 | `docs/FDD.md` | Resiliência | Ordenação por created_at com worker único; limitação conhecida | `TRANSCRICAO` | [09:13] Larissa |
| FDD-RES-09 | `docs/FDD.md` | Proposta | Crash do worker: reset de linhas PROCESSING antigas para PENDING (60s, a confirmar) | `TRANSCRICAO` | [09:08] Diego |
| FDD-RES-10 | `docs/FDD.md` | Resiliência | Encerramento: SIGINT e SIGTERM terminam o ciclo e desconectam o Prisma, como em server.ts | `CODIGO` | `src/server.ts` |
| FDD-DEP-03 | `docs/FDD.md` | Dependência | Compatibilidade: só rotas novas; PATCH /orders/:id/status ganha escrita extra e novo modo de falha | `CODIGO` | `src/modules/orders/order.routes.ts` |
| FDD-DEP-04 | `docs/FDD.md` | Dependência | Migration aditiva com 4 tabelas novas, sem alterar as existentes | `CODIGO` | `prisma/schema.prisma` |
| FDD-DEP-05 | `docs/FDD.md` | Dependência | Worker é um segundo processo, mesma imagem e mesmas variáveis de ambiente | `TRANSCRICAO` | [09:11] Diego |
| FDD-ACE-05 | `docs/FDD.md` | Critério de aceite | Mudança de status gera exatamente uma linha de outbox por webhook interessado, na mesma transação | `TRANSCRICAO` | [09:40] Bruno |
| FDD-ACE-06 | `docs/FDD.md` | Critério de aceite | Falha forçada na outbox desfaz status, histórico e estoque | `TRANSCRICAO` | [09:40] Bruno |
| FDD-ACE-07 | `docs/FDD.md` | Critério de aceite | Payload e headers do envio conforme 5.8; assinatura verificável | `TRANSCRICAO` | [09:44] Diego |
| FDD-ACE-08 | `docs/FDD.md` | Critério de aceite | Rotação: 24h válidas as duas secrets, depois só a nova | `TRANSCRICAO` | [09:21] Sofia |
| FDD-ACE-09 | `docs/FDD.md` | Critério de aceite | 2xx marca DELIVERED; falha reagenda; esgotada vai para a DLQ com motivo e timestamp | `TRANSCRICAO` | [09:18] Diego |
| FDD-ACE-10 | `docs/FDD.md` | Critério de aceite | URL http:// rejeitada; payload acima de 64KB rejeitado | `TRANSCRICAO` | [09:23] Sofia |
| FDD-ACE-11 | `docs/FDD.md` | Critério de aceite | GET /webhooks/:id/deliveries devolve no máximo 100 registros | `TRANSCRICAO` | [09:34] Marcos |
| FDD-ACE-12 | `docs/FDD.md` | Critério de aceite | Worker roda por npm run worker em processo distinto e encerra limpo em SIGTERM | `TRANSCRICAO` | [09:11] Larissa |
| FDD-PROP-01 | `docs/FDD.md` | Proposta | Nome publishWebhookEvent em webhook.publisher.ts (arquivo novo) | `TRANSCRICAO` | [09:41] Bruno |
| FDD-PROP-02 | `docs/FDD.md` | Proposta | Secret só devolvida na criação e na rotação | `TRANSCRICAO` | [09:31] Marcos |
| FDD-PROP-03 | `docs/FDD.md` | Proposta | Deliveries sem paginação, corpo da resposta truncado em 1KB | `TRANSCRICAO` | [09:34] Marcos |
| FDD-PROP-04 | `docs/FDD.md` | Proposta | X-Timestamp em ISO 8601 | `TRANSCRICAO` | [09:44] Diego |
| FDD-PROP-05 | `docs/FDD.md` | Proposta | Secret de 32 bytes aleatórios em hexadecimal | `TRANSCRICAO` | [09:46] Sofia |
| FDD-PROP-06 | `docs/FDD.md` | Proposta | Secret armazenada de forma recuperável (HMAC exige a secret) | `TRANSCRICAO` | [09:20] Sofia |
| FDD-PROP-07 | `docs/FDD.md` | Proposta | Eventos de webhook removido ou inativo marcados FAILED sem DLQ | `TRANSCRICAO` | [09:33] Bruno |
| FDD-PROP-08 | `docs/FDD.md` | Proposta | Índice composto (status, nextAttemptAt) e events com mínimo de 1 item | `TRANSCRICAO` | [09:08] Diego |
| FDD-PROP-09 | `docs/FDD.md` | Proposta | HTTPS aplicado no WebhookService com WEBHOOK_INVALID_URL; alternativa: regra no Zod com VALIDATION_ERROR | `TRANSCRICAO` | [09:23] Sofia |
| FDD-PROP-10 | `docs/FDD.md` | Proposta | Logger filho do worker e nomes de eventos de log em snake_case (webhook_*) | `CODIGO` | `src/shared/logger/index.ts` |
