# RFC — Sistema de Webhooks de Notificação de Pedidos

## 1. Metadados

| Campo | Valor |
| --- | --- |
| **Autor** | Larissa (Tech Lead), que assumiu abrir o documento de design em [09:50] |
| **Status** | Em revisão |
| **Data** | 2026-12-07 (submissão do RFC). A transcrição informa apenas "quinta-feira, 09:00" para a reunião, sem data |
| **Revisores** | Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Segurança) `RFC-META-01` |
| **Revisão técnica prevista** | Sessão de Larissa com Bruno e Diego antes de codar [09:50]; revisão de segurança da Sofia, com ao menos 2 dias úteis, antes do deploy [09:46] `RFC-META-02` `RFC-REV-01` |

## 2. Resumo executivo (TL;DR)

Propomos notificar clientes B2B por webhook sempre que o status de um pedido mudar. Em vez de chamar o cliente de dentro do `changeStatus`, gravamos o evento numa tabela **outbox no MySQL**, na mesma transação da mudança de status. Um **worker em processo separado** lê a outbox por polling a cada 2 segundos e envia o HTTP assinado com **HMAC-SHA256**. Falhas são reenviadas com **backoff exponencial (5 reenvios após o envio inicial; leitura a confirmar, ver Q11)** e, esgotadas, vão para uma **DLQ** com replay manual por ADMIN. A garantia é **at-least-once**, com `X-Event-Id` para deduplicação no cliente. Tudo reaproveita os padrões do projeto e não adiciona infraestrutura nova. Estimativa: 3 sprints, incluindo a revisão de segurança [09:46].

## 3. Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados quando o status de seus pedidos muda. Hoje consultam `GET /orders` periodicamente, o que deixa a integração lenta e cara para eles. A Atlas indicou que pode migrar para um concorrente se a entrega não ocorrer até o fim do trimestre [09:00 Marcos]. Para eles, "tempo real" significa menos de 10 segundos [09:02 Marcos]. O fluxo é **somente de saída**: eles recebem, não enviam [09:02 Marcos]. `RFC-CTX-01` `RFC-CTX-02` `RFC-CTX-03`

O ponto técnico sensível é o `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). Ele já executa, numa única `prisma.$transaction`, a atualização do pedido, o registro em `order_status_history` e o ajuste de estoque. Uma chamada HTTP nesse caminho ligaria a latência e a disponibilidade de cada cliente à mudança de status de todos os pedidos [09:04 Bruno]. A aplicação hoje não tem eventos, filas nem notificação externa. `RFC-CTX-04`

## 4. Proposta técnica

Visão geral dos componentes: `RFC-PROP-01`

```mermaid
flowchart LR
  A[API: OrderService.changeStatus] -->|mesma transação| B[(MySQL: webhook_outbox)]
  A --> H[(orders, order_status_history)]
  B -->|polling 2s| W[Worker: src/worker.ts]
  W -->|HTTPS + HMAC-SHA256| C[Endpoint do cliente]
  W -->|falha, backoff| B
  W -->|esgotou tentativas| D[(webhook_dead_letter)]
  D -->|replay manual, ADMIN| B
  CFG[API: módulo webhooks, CRUD de configuração] --> M[(configuração de webhooks)]
  A -.consulta filtro de status.-> M
```

Os blocos da proposta, cada um com sua decisão registrada:

- **Outbox transacional no MySQL.** O evento nasce na mesma transação da mudança de status, então não existe status alterado sem evento, nem o inverso. Se nenhum webhook do customer quer aquele status, nada é gravado ([ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md)).
- **Payload em snapshot.** O evento é gravado já renderizado, refletindo o pedido no momento da mudança ([ADR-007](adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md)).
- **Worker separado com polling de 2s**, em nova entry-point `src/worker.ts` (`npm run worker`), seguindo o modelo de `src/server.ts`. Ordenação garantida só por `order_id` e só com um worker ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md)).
- **Retry e DLQ.** Backoff exponencial e, esgotado, DLQ em tabela própria com replay manual por ADMIN ([ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md)). A contagem de tentativas depende de confirmação (Q11).
- **Segurança de envio.** HMAC-SHA256 sobre o corpo, secret única por endpoint, rotação com 24h de convivência ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)). A URL deve ser HTTPS [09:23 Sofia]. `RFC-PROP-05`
- **Semântica de entrega.** At-least-once, com `X-Event-Id` para o cliente deduplicar ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).
- **Reuso do projeto.** Módulo `src/modules/webhooks`, `AppError`, códigos `WEBHOOK_*`, Pino, error middleware e Zod ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)).

**Superfície para o cliente (visão geral).** Autenticados por JWT, qualquer role: cadastrar, editar, remover e listar webhooks de um customer (com lista de status desejados e `customer_id` informado no body ou no path, não vindo do JWT) [09:31–09:33 Marcos, Larissa, Bruno], rotacionar a secret [09:21 Sofia] e consultar as últimas 100 entregas em `GET /webhooks/:id/deliveries` [09:34 Marcos]. Somente ADMIN: replay da DLQ em `POST /admin/webhooks/dead-letter/:id/replay` [09:35–09:36]. Contratos, payload e headers estão no FDD. `RFC-PROP-02` `RFC-PROP-03` `RFC-PROP-04`

**Fora do escopo desta fase:** e-mail ao cliente em falhas [09:37 Larissa], dashboard visual [09:40 Larissa], arquivamento de eventos entregues [09:08 Diego], escala com múltiplos workers [09:13 Diego], exactly-once [09:25 Diego] e webhooks de entrada [09:02 Marcos]. `RFC-ESC-01`

## 5. Alternativas consideradas

| ID | Alternativa | Por que foi descartada (trade-off) |
| --- | --- | --- |
| RFC-ALT-01 | **Disparo HTTP síncrono dentro do `changeStatus`** | Simples, mas um cliente lento trava mudanças de status de outros pedidos, e cliente fora do ar não pode causar rollback da mudança de status [09:04 Bruno; 09:06 Diego]. |
| RFC-ALT-02 | **Redis Streams ou Redis Cluster como fila** | Entrega assíncrona, mas exige infraestrutura nova para um time pequeno. Considerado overengineering [09:07 Larissa e Diego]. |
| RFC-ALT-03 | **Trigger/listener no banco para acordar o worker** | Seria mais reativo, mas o MySQL não tem NOTIFY/LISTEN. Triggers só executam SQL e não avisam processo externo [09:09 Diego]. Polling de 2s cumpre o limite de 10s. |
| RFC-ALT-04 | **Retry indefinido ou apenas 3 tentativas** | Indefinido deixa eventos pendurados se o cliente sumir. Três cobre pouco: cerca de 30 minutos, e já houve cliente com 2 horas de indisponibilidade [09:15–09:16 Diego]. |
| RFC-ALT-05 | **Exactly-once** | Exigiria coordenação dos dois lados e muito mais complexidade. Optamos por at-least-once com deduplicação no cliente, como Stripe e GitHub [09:25 Diego]. |
| RFC-ALT-06 | **Secret global da plataforma** | Um vazamento comprometeria todos os clientes. A secret é por endpoint [09:21 Sofia]. |

## 6. Questões em aberto

**Levantadas na reunião e não decididas ou adiadas**

1. `RFC-Q-01` **Rate limiting de envio por cliente.** Com 50 pedidos mudando de status em um minuto, o cliente recebe 50 chamadas. "Observar e decidir depois" [09:38–09:39 Diego, Larissa].
2. `RFC-Q-02` **Ordenação e escala com múltiplos workers.** Hoje só há garantia por `order_id` com um worker. Para escalar, as opções citadas são particionar por `order_id` ou lock pessimista, sem decisão [09:12–09:13 Diego].
3. `RFC-Q-03` **Arquivamento de eventos entregues** (cerca de 30 dias). Mencionado como "fora do escopo dessa feature" [09:08 Diego]; falta definir quando e como.
4. `RFC-Q-04` **Aviso ao cliente por e-mail após falhas repetidas.** Adiado para uma próxima fase, depois de medir o impacto [09:37 Larissa].
5. `RFC-Q-05` **Nome do arquivo do processador do worker.** `webhook.worker.ts` ou `webhook.processor.ts` [09:28 Bruno]. Sem decisão registrada.
6. `RFC-Q-06` **Endurecimento de permissões do CRUD.** Por ora qualquer role autenticada pode gerenciar webhooks; "mais pra frente" pode endurecer [09:37 Sofia].

**Lacunas identificadas na análise (não discutidas na reunião)**

7. `RFC-Q-07` **Evento na criação do pedido.** `OrderService.create` grava o pedido já como `PENDING`, sem passar por `changeStatus` (`src/modules/orders/order.service.ts`). A reunião definiu o gancho apenas no `changeStatus` [09:40 Bruno]; não está definido se a criação deve gerar evento.
8. `RFC-Q-08` **Detalhes da assinatura e da secret.** Formato de `X-Signature`, armazenamento da secret em repouso e comportamento da assinatura durante as 24h de convivência não foram definidos.
9. `RFC-Q-09` **Recuperação de eventos presos em "processando"** após queda do worker e tamanho do lote de leitura: não definidos.
10. `RFC-Q-10` **Observabilidade.** O projeto tem apenas Pino. Métricas e tracing não foram discutidos na reunião.

11. `RFC-Q-11` **Contagem de "5 tentativas".** A reunião diz "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h" [09:17 Larissa] e "total 5 tentativas" [09:48 Larissa], e fala em "quase 15 horas entre primeira falha e última tentativa" [09:17 Diego]. Os cinco intervalos somam 14h36m, o que exige o envio inicial mais 5 reenvios (6 envios). Com 5 envios no total só haveria 4 intervalos (2h36m). A proposta adota a primeira leitura ([ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md), FDD 4.3); Larissa e Diego precisam confirmar. Se a leitura mudar, ADR-003, PRD-FR-09 e FDD 4.3 mudam junto.

Os itens 7 a 11 serão tratados como propostas explícitas no FDD, até confirmação dos revisores.

## 7. Impacto e riscos

**Impacto no sistema existente**
- `OrderService.changeStatus` passa a chamar `publishWebhookEvent(tx, order, fromStatus, toStatus)` dentro da transação. Se a gravação na outbox falhar, a mudança de status sofre rollback [09:40–09:41 Bruno, Diego]. É a única alteração em código de pedidos. `RFC-IMP-01`
- Novo processo a implantar (worker) e novo script `npm run worker`. Não há infraestrutura nova além do MySQL atual.
- Novas tabelas: outbox, DLQ e configuração de webhooks, e provavelmente um registro das entregas para o endpoint de histórico. Esta última tabela não foi discutida e será definida no FDD.
- Novos endpoints públicos e um endpoint administrativo.

**Riscos**

| ID | Risco | Mitigação / observação |
| --- | --- | --- |
| RFC-RISK-01 | Prazo: a Atlas quer entrega até o fim de novembro [09:45 Marcos]. Estimativa de 3 sprints [09:46 Larissa] | Revisão de segurança já reservada (2 dias úteis) [09:46 Sofia]. Sem folga explícita; o risco é da estimativa. |
| RFC-RISK-02 | Latência: polling de 2s mais envio, contra o limite de 10s [09:02 Marcos] | Aceita pela equipe [09:10 Larissa]. Timeout de envio de 10s [09:42 Diego] é uma falha por tentativa, não um teto de entrega. |
| RFC-RISK-03 | Transação do `changeStatus` fica mais pesada | Mantida mínima: uma escrita a mais, sem chamada externa. |
| RFC-RISK-04 | Entregas duplicadas | Esperadas por desenho. Exige documentação destacada no portal de desenvolvedores [09:26 Marcos]. |
| RFC-RISK-05 | Perda de ordenação ao escalar workers | Limitação conhecida e documentada [09:13 Larissa]. |
| RFC-RISK-06 | Vazamento de secret por cliente | Secret por endpoint, rotação com 24h de convivência [09:21–09:22 Sofia, Diego]. |
| RFC-RISK-07 | Crescimento da outbox sem arquivamento | Índices em status e `created_at` [09:08 Diego]. Arquivamento fora do escopo. |
| RFC-RISK-08 | Replay indevido da DLQ | Role ADMIN com `requireRole` e log de quem executou [09:36 Sofia, Larissa]. |
| RFC-RISK-09 | Bloqueio entre clientes: o worker envia em sequência, com timeout de 10s por chamada; um endpoint sem resposta atrasa os demais e pode estourar a meta de 10s [09:42 Diego] | Não definido na reunião. Opções propostas no FDD (risco FDD-RISK-10): concorrência limitada entre webhooks diferentes ou lote menor. Meta vale "no caso normal" [09:02 Marcos]. |

## 8. Decisões relacionadas

- [ADR-001 — Outbox transacional no MySQL](adrs/ADR-001-outbox-transacional-no-mysql.md)
- [ADR-002 — Worker em processo separado com polling de 2 segundos](adrs/ADR-002-worker-separado-com-polling.md)
- [ADR-003 — Retry com backoff exponencial e DLQ](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004 — Assinatura HMAC-SHA256 com secret por endpoint](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005 — Entrega at-least-once com `X-Event-Id`](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006 — Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007 — Payload renderizado na inserção da outbox](adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md)

O detalhamento de implementação (fluxos, contratos, matriz de erros, observabilidade, integração com os arquivos existentes) está no [FDD](FDD.md).
