# FDD — Sistema de Webhooks de Notificação de Pedidos

> **Convenções deste documento**
> - `[hh:mm]` refere-se à `TRANSCRICAO.md`. Caminhos de arquivo referem-se ao código atual.
> - **[PROPOSTA]** marca o que a reunião não definiu e que é necessário para implementar. Não é decisão tomada e está sujeito à revisão descrita no [RFC](RFC.md).
> - Arquivos marcados **(novo)** ainda não existem.
> - A argumentação das decisões está nos [ADRs](adrs/README.md). Aqui está o "como construir".

## 1. Contexto e motivação técnica

Três clientes B2B querem ser notificados quando o status de um pedido muda, com entrega abaixo de 10 segundos [09:00 Marcos; 09:02 Marcos]. A aplicação não tem eventos, filas nem notificação externa. O ponto de mudança é `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que já roda numa `prisma.$transaction` pesada [09:04 Bruno].

Decisões já fechadas que moldam este documento: outbox transacional no MySQL ([ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md)), worker separado com polling de 2s ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md)), retry com backoff e DLQ ([ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md)), HMAC-SHA256 por endpoint ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)), at-least-once ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)), reuso de padrões ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)) e payload em snapshot ([ADR-007](adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md)).

## 2. Objetivos técnicos

1. `FDD-OBJ-01` Nunca haver mudança de status sem evento correspondente, nem evento sem mudança de status [09:40 Bruno; 09:41 Diego].
2. `FDD-OBJ-02` Entregar o evento ao cliente em menos de 10 segundos no caso normal [09:02 Marcos], com polling de 2s [09:09 Diego].
3. `FDD-OBJ-03` Isolar a mudança de status da disponibilidade de qualquer cliente [09:04 Bruno].
4. `FDD-OBJ-04` Garantia at-least-once, com identificador único por evento para deduplicação [09:25 Diego].
5. `FDD-OBJ-05` Autenticar cada envio com HMAC-SHA256 e secret por endpoint [09:22 Sofia].
6. `FDD-OBJ-06` Recuperar-se de indisponibilidades de até cerca de 15 horas por retry; além disso, DLQ e replay manual [09:17 Diego].
7. `FDD-OBJ-07` Entregar o módulo no padrão dos módulos existentes, sem dependências de infraestrutura novas [09:30 Larissa].

## 3. Escopo e exclusões

**Dentro do escopo**
- Tabelas de configuração, outbox, DLQ e histórico de entregas.
- CRUD de configuração de webhooks, rotação de secret, consulta das últimas 100 entregas e replay da DLQ [09:31–09:36].
- Publicação do evento dentro de `changeStatus`.
- Worker (`src/worker.ts`) com polling, envio assinado, retry e DLQ.
- Filtro de eventos por status, aplicado na inserção da outbox [09:33–09:34].

**Fora do escopo (descartado ou adiado na reunião)**
- Webhooks de entrada [09:02 Marcos].
- Aviso por e-mail ao cliente após falhas [09:37 Larissa].
- Rate limiting de envio: "observar e decidir depois" [09:39 Larissa].
- Dashboard visual [09:40 Larissa].
- Arquivamento de eventos entregues (cerca de 30 dias) [09:08 Diego].
- Escala com múltiplos workers e ordenação global [09:13 Diego; Larissa].
- Exactly-once [09:25 Diego].

## 4. Fluxos detalhados

### 4.1 Criação do evento na outbox

Ocorre dentro de `OrderService.changeStatus`, na mesma `prisma.$transaction` [09:40 Bruno].

1. A transação valida a transição, ajusta estoque, atualiza `orders` e grava `order_status_history`, como hoje.
2. `FDD-FLX-01` **Logo após o `orderStatusHistory.create`** e antes do `findUnique` final, `changeStatus` chama `publishWebhookEvent(tx, order, from, to)` [09:41 Bruno].
3. `FDD-PROP-01` `publishWebhookEvent` é função (arquivo novo `src/modules/webhooks/webhook.publisher.ts`, **[PROPOSTA]** de nome) que recebe o `tx` e não depende de repository injetado [09:41 Diego].
4. `FDD-FLX-02` A função consulta os webhooks **ativos** do `order.customerId` e mantém apenas os que incluem `to` na lista de status [09:33–09:34]. Se nenhum sobrar, retorna sem inserir [09:34 Bruno].
5. `FDD-FLX-03` Para cada webhook que sobra, monta o payload renderizado (seção 5.8) e insere **uma linha na outbox** com status `PENDING`. **[PROPOSTA]** uma linha por par (evento, webhook): o `X-Event-Id` é um UUID gerado quando o evento entra na outbox [09:25 Diego] e `X-Webhook-Id` identifica o endpoint [09:44 Sofia]; uma linha por endpoint permite retry e DLQ independentes.
6. `FDD-FLX-04` Se o payload serializado exceder **64KB**, lança `WebhookPayloadTooLargeError` [09:24 Larissa]. Por ocorrer dentro da transação, isso desfaz a mudança de status, o que é coerente com [09:40 Bruno]; com payload sem `items` o limite não deve ser atingido [09:43 Diego].
7. `FDD-FLX-05` Qualquer falha na inserção propaga a exceção e a transação inteira sofre rollback [09:40 Bruno].

**Fora do gancho:** `OrderService.create` grava o pedido como `PENDING` direto, sem passar por `changeStatus`, e **não** publica evento. A reunião só definiu o gancho em `changeStatus` [09:40 Bruno]. Ver Questões em aberto no RFC (item 7). `FDD-FLX-06`

### 4.2 Processamento pelo worker

Entry-point `src/worker.ts` (novo), modelada em `src/server.ts` [09:11 Larissa]: sobe, registra `SIGINT`/`SIGTERM`, desconecta o Prisma e sai. Processo separado da API, com `PrismaClient` próprio e mesma `DATABASE_URL` [09:11 Diego; 09:30 Bruno]. A lógica fica em `src/modules/webhooks/webhook.processor.ts` (novo); o nome `webhook.worker.ts` também foi citado e não foi decidido [09:28 Bruno]. `FDD-WRK-02` `FDD-INT-09`

A cada **2 segundos** [09:09 Diego] o loop executa: `FDD-WRK-01`

1. `FDD-WRK-03` `FDD-RES-09` **[PROPOSTA]** Recuperação: linhas em `PROCESSING` há mais de um limite configurável (valor inicial sugerido: 60s, a confirmar) voltam a `PENDING`. Cobre queda do worker no meio de um envio. Pode gerar reenvio, aceito pelo at-least-once.
2. Busca os eventos `PENDING` com `next_attempt_at <= agora`, ordenados por `created_at`, em **lote pequeno** [09:08 Diego; 09:12 Diego]. Tamanho do lote não definido na reunião. **[PROPOSTA]** valor inicial 20, constante do módulo.
3. Para cada evento, em ordem: marca `PROCESSING` com `UPDATE ... WHERE id = ? AND status = 'PENDING'`; carrega o webhook; assina e envia (4.2.1); grava a tentativa em `webhook_deliveries`; e então marca `DELIVERED` (sucesso) ou aplica 4.3 (falha).
4. Fim do ciclo, aguarda o próximo tick. **Limitação:** o loop é sequencial; um endpoint que não responde ocupa o worker por até 10s por evento (seção 12, risco de bloqueio entre clientes). Se o ciclo demorar mais que 2s, o próximo começa ao terminar (sem execuções concorrentes), mantendo single-worker.

**Ordenação.** Com um worker, a ordem é por `created_at` e portanto implícita por `order_id` [09:12 Diego]. Um evento em espera de retry não bloqueia eventos posteriores do mesmo pedido, então um retry pode chegar depois de um evento mais novo. Isso é consistente com a limitação documentada: não há garantia de ordenação global [09:13 Larissa]. `FDD-WRK-05` `FDD-RES-08`

#### 4.2.1 Envio HTTP

- `POST` na URL do webhook, corpo `application/json` com o payload gravado (snapshot, ADR-007).
- **Timeout de 10 segundos** [09:42 Diego]; estouro conta como falha.
- `FDD-WRK-04` **[PROPOSTA]** Sucesso = resposta `2xx`. Redirecionamentos não são seguidos (tratados como falha). Qualquer outro status, erro de rede ou timeout é falha. A reunião não definiu o critério de sucesso.
- **[PROPOSTA]** Cliente HTTP: `fetch` nativo do Node com `AbortSignal.timeout(10_000)`, sem nova dependência (`engines.node >= 20` em `package.json`).
- Headers: ver 5.8.

### 4.3 Retry · `FDD-RTY-01`

Falha na entrega incrementa `attempts` e agenda o próximo envio [09:15–09:17].

| Falha nº (após o envio inicial) | Espera até o próximo envio |
| --- | --- |
| 1ª | 1 minuto |
| 2ª | 5 minutos |
| 3ª | 30 minutos |
| 4ª | 2 horas |
| 5ª | 12 horas |
| 6ª | esgotou: vai para a DLQ |

- O evento volta a `PENDING` com `next_attempt_at = agora + espera`.
- `FDD-RTY-02` **Interpretação de "5 tentativas"** (**[PROPOSTA]** a confirmar pelos revisores; ver Q11 do [RFC](RFC.md)): envio inicial mais **5 retentativas**, uma por intervalo. A reunião também diz "total 5 tentativas" [09:48 Larissa]; a argumentação e a conta estão no [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md). Se a leitura mudar, esta tabela muda.
- **[PROPOSTA]** Sem jitter; a reunião não discutiu.

### 4.4 DLQ e replay

**Ida para a DLQ.** Na falha após a última retentativa, em uma única transação: marca a linha da outbox como `FAILED` e insere em `webhook_dead_letter` o payload, o motivo da falha e o timestamp [09:18 Diego]. Registra log `webhook_dead_lettered`. `FDD-DLQ-01`

**Replay** — `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (5.10) [09:18 Diego; 09:35 Diego]:

1. Exige `authenticate` + `requireRole('ADMIN')` [09:36 Larissa].
2. Localiza o registro da DLQ; inexistente: `WEBHOOK_DEAD_LETTER_NOT_FOUND`.
3. **[PROPOSTA]** Recoloca o evento na outbox como pendente reaproveitando a mesma linha e o mesmo `event_id` (`status = PENDING`, `attempts = 0`, `next_attempt_at = agora`), de modo que o cliente que já tenha processado o evento o deduplica. Marca o registro da DLQ com `replayed_at` e `replayed_by_id`, preservando a evidência. Um registro já reprocessado retorna `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`. `FDD-DLQ-02`
4. **Registra em log quem executou o replay** [09:36 Sofia], com o `req.user.id`.

## 5. Contratos públicos

### 5.1 Convenções

- `FDD-CONTRATO-11` **[PROPOSTA]** Prefixo: os caminhos da reunião aparecem sem prefixo. O código monta a API em `/api/v1` (`src/app.ts`, `src/routes/index.ts`); adota-se `/api/v1/webhooks` e `/api/v1/admin/webhooks/...`.
- Autenticação: `Authorization: Bearer <JWT>` via `authenticate`. CRUD aberto a qualquer role autenticada [09:36 Marcos; 09:37 Sofia]; replay só `ADMIN`.
- `customer_id` não vem do JWT: é informado no body ou no path [09:32 Larissa]. **[PROPOSTA]** body em `POST`, query string em `GET` (lista).
- `FDD-CONTRATO-12` Formato de erro do projeto: `{ "error": { "code", "message", "details?" } }` (`src/middlewares/error.middleware.ts`). Listas: `{ "data": [...], "pagination": {...} }` (`src/shared/http/response.ts`).
- Nomes de campos de API em camelCase, como nos demais módulos (`customerId`, `totalCents`). O **payload enviado ao cliente** segue a lista snake_case da reunião [09:43 Diego].
- `FDD-PROP-09` URL **HTTPS obrigatória** [09:23 Sofia]. **[PROPOSTA]** O schema Zod valida só o formato de URL. A regra HTTPS é aplicada pelo `WebhookService` (função `assertHttpsUrl`), que lança `WebhookInvalidUrlError` (`400 WEBHOOK_INVALID_URL`, código citado em [09:28 Bruno]). Motivo: o `errorMiddleware` converte todo `ZodError` em `VALIDATION_ERROR`, então uma regra HTTPS dentro do Zod nunca produziria o código `WEBHOOK_INVALID_URL`. Alternativa para os revisores: manter a regra no Zod, como disse [09:23 Sofia], e aceitar `400 VALIDATION_ERROR` com `details` no campo `url`; nesse caso `WEBHOOK_INVALID_URL` sai da matriz.
- `FDD-PROP-02` **[PROPOSTA]** A secret só é devolvida na criação e na rotação. Nas demais respostas não aparece.

### 5.2 `POST /api/v1/webhooks` — cadastrar webhook · `FDD-CONTRATO-01`

Request:

```json
{
  "customerId": "5f0c1b9e-2a1d-4a53-9a10-2c3f6a7d8e11",
  "url": "https://api.atlas.example/hooks/orders",
  "events": ["SHIPPED", "DELIVERED"]
}
```

- `events`: lista de valores do enum `OrderStatus` (`PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`) [09:31 Marcos; 09:33 Marcos]. **[PROPOSTA]** mínimo de 1 item.

Response `201 Created`:

```json
{
  "id": "a3b1c2d4-0000-4000-8000-000000000001",
  "customerId": "5f0c1b9e-2a1d-4a53-9a10-2c3f6a7d8e11",
  "url": "https://api.atlas.example/hooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "3f9c...e1 (gerada pelo sistema, exibida somente agora)",
  "createdAt": "2026-01-15T12:00:00.000Z"
}
```

Status: `201`; `400 VALIDATION_ERROR` (corpo inválido) ou `400 WEBHOOK_INVALID_URL` (URL não HTTPS, ver 5.1); `401`; `404` customer inexistente (`NotFoundError('Customer')`, código `NOT_FOUND`).

### 5.3 `GET /api/v1/webhooks?customerId=<uuid>` — listar webhooks de um customer · `FDD-CONTRATO-02`

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "a3b1c2d4-0000-4000-8000-000000000001",
      "customerId": "5f0c1b9e-2a1d-4a53-9a10-2c3f6a7d8e11",
      "url": "https://api.atlas.example/hooks/orders",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-01-15T12:00:00.000Z",
      "updatedAt": "2026-01-15T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

Status: `200`; `400` (customerId ausente ou inválido); `401`. Webhooks removidos não aparecem (ver 5.5).

### 5.4 `PATCH /api/v1/webhooks/:id` — editar webhook · `FDD-CONTRATO-03`

Request (qualquer subconjunto) [09:33 Bruno]:

```json
{ "url": "https://api.atlas.example/hooks/v2/orders", "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

Response `200 OK` (webhook atualizado, sem `secret`):

```json
{
  "id": "a3b1c2d4-0000-4000-8000-000000000001",
  "customerId": "5f0c1b9e-2a1d-4a53-9a10-2c3f6a7d8e11",
  "url": "https://api.atlas.example/hooks/v2/orders",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T14:20:00.000Z"
}
```

Status: `200`; `400 VALIDATION_ERROR` ou `400 WEBHOOK_INVALID_URL` (ver 5.1); `401`; `404 WEBHOOK_NOT_FOUND`. A edição não altera eventos já gravados na outbox, pois o payload é um snapshot (ADR-007).

### 5.5 `DELETE /api/v1/webhooks/:id` — remover webhook · `FDD-CONTRATO-04`

Response `204 No Content`. Status: `204`; `401`; `404 WEBHOOK_NOT_FOUND`.

**[PROPOSTA]** Remoção lógica (`deleted_at`), para preservar o histórico de entregas e a integridade das chaves estrangeiras. Eventos ainda pendentes de um webhook removido ou inativo não são enviados: o worker os marca `FAILED` com motivo `WEBHOOK_ENDPOINT_INACTIVE`, sem DLQ. A reunião não definiu o destino desses eventos. `FDD-PROP-07`

### 5.6 `POST /api/v1/webhooks/:id/rotate-secret` — rotacionar secret · `FDD-CONTRATO-05`

A reunião exige o endpoint ("pedir nova secret pela API"), mas **não define caminho nem método** [09:21 Sofia]. **[PROPOSTA]** `POST /api/v1/webhooks/:id/rotate-secret`. Sem body.

Response `200 OK`:

```json
{
  "id": "a3b1c2d4-0000-4000-8000-000000000001",
  "secret": "b7d2...49 (nova secret, exibida somente agora)",
  "previousSecretExpiresAt": "2026-01-16T12:00:00.000Z"
}
```

Semântica: gera nova secret; a anterior continua válida por **24 horas**, depois deixa de valer [09:21 Sofia; 09:22 Sofia]. Status: `200`; `401`; `404 WEBHOOK_NOT_FOUND`. Ver 5.9 para a assinatura durante a janela.

### 5.7 `GET /api/v1/webhooks/:id/deliveries` — últimas entregas · `FDD-CONTRATO-06`

Retorna as **últimas 100 entregas** com sucesso/falha, payload, resposta e tempo de resposta [09:34 Marcos].

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "d1e2f3a4-0000-4000-8000-000000000009",
      "eventId": "9a8b7c6d-1111-4222-8333-444455556666",
      "attempt": 2,
      "success": false,
      "httpStatus": 503,
      "responseBody": "Service Unavailable",
      "responseTimeMs": 412,
      "payload": { "event_type": "order.status_changed", "order_number": "ORD-000123", "to_status": "SHIPPED" },
      "attemptedAt": "2026-01-15T12:03:00.000Z"
    }
  ]
}
```

Status: `200`; `401`; `404 WEBHOOK_NOT_FOUND`. **[PROPOSTA]** Sem paginação (teto fixo de 100), ordenado do mais recente ao mais antigo. A tabela de tentativas não foi discutida na reunião (seção 6, `webhook_deliveries`). O corpo da resposta do cliente é truncado (**[PROPOSTA]** 1KB) para não inflar a tabela. `FDD-PROP-03`

### 5.8 Chamada de saída ao cliente (webhook entregue) · `FDD-CONTRATO-08`

`POST <url do webhook>`, `Content-Type: application/json`.

Headers [09:44 Diego; 09:44 Sofia]: `FDD-CONTRATO-09` `FDD-CONTRATO-10`

| Header | Valor |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento, gerado na inserção na outbox; não muda entre retentativas |
| `X-Signature` | HMAC-SHA256 do corpo (ver 5.9) |
| `X-Timestamp` | momento do envio (permite ao cliente detectar replay) |
| `X-Webhook-Id` | id do webhook cadastrado |

Corpo [09:43 Diego]:

```json
{
  "event_id": "9a8b7c6d-1111-4222-8333-444455556666",
  "event_type": "order.status_changed",
  "timestamp": "2026-01-15T12:00:01.000Z",
  "order_id": "7c1e4f02-3b3a-4c55-8d5e-0a1b2c3d4e5f",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "5f0c1b9e-2a1d-4a53-9a10-2c3f6a7d8e11",
  "total_cents": 125000
}
```

- Sem `items`; o cliente consulta `GET /orders/:id` se precisar de detalhes [09:43 Diego].
- `order_number` segue o formato `ORD-NNNNNN` gerado por `reserveOrderNumber` em `order.service.ts`.
- `FDD-PROP-04` **[PROPOSTA]** `X-Timestamp` em formato ISO 8601, como o campo `timestamp`; a reunião não fixou o formato.
- Semântica para o cliente: responder `2xx` em até 10s; at-least-once, então deduplicar por `X-Event-Id` [09:25 Diego].

### 5.9 Assinatura `X-Signature` · `FDD-SIG-01`

- Algoritmo: **HMAC-SHA256 sobre o corpo do request**, com a secret do endpoint [09:22 Sofia].
- **[PROPOSTA]** Formato do valor: `sha256=<hex>`. O timestamp **não** entra no conteúdo assinado (a reunião diz "sobre o corpo"). O cliente que quiser proteção contra replay compara `X-Timestamp` por conta própria [09:44 Diego].
- **[PROPOSTA]** Durante a janela de 24h após uma rotação, o worker envia **duas assinaturas** no mesmo header, separadas por vírgula: `sha256=<hmac com a nova>,sha256=<hmac com a anterior>`. Assim o cliente com qualquer das duas secrets valida o envio. A reunião diz que a antiga "fica válida em paralelo" [09:21 Sofia], mas não define o mecanismo.
- `FDD-PROP-05` **[PROPOSTA]** Geração da secret: 32 bytes aleatórios (`crypto.randomBytes`) em hexadecimal. A revisão de segurança da Sofia cobrirá geração e HMAC [09:46 Sofia].

### 5.10 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — replay manual · `FDD-CONTRATO-07`

Auth: `authenticate` + `requireRole('ADMIN')` [09:36 Larissa]. Sem body.

Response `200 OK`:

```json
{
  "id": "e5f6a7b8-0000-4000-8000-0000000000aa",
  "eventId": "9a8b7c6d-1111-4222-8333-444455556666",
  "status": "PENDING",
  "replayedAt": "2026-01-16T09:30:00.000Z",
  "replayedById": "1b2c3d4e-0000-4000-8000-0000000000bb"
}
```

Status: `200`; `401`; `403 FORBIDDEN` (role não ADMIN, de `requireRole`); `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`; `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.

## 6. Modelo de dados

Todas as tabelas seguem o padrão de `prisma/schema.prisma`: chave `String @id @default(uuid()) @db.Char(36)`, nomes de tabela em snake_case via `@@map`, campos camelCase, `createdAt`/`updatedAt` [09:51 Larissa]. Uma nova migration do Prisma cria as tabelas. Os campos abaixo são a base para implementação; apenas o que a reunião cita está referenciado, o resto é **[PROPOSTA]**. `FDD-MOD-01`

| Tabela | Campos principais |
| --- | --- |
| `webhook_endpoints` | `id`, `customerId`, `url`, `secret`, `previousSecret?`, `previousSecretExpiresAt?`, `events` (Json: lista de `OrderStatus`), `active`, `deletedAt?`, `createdAt`, `updatedAt`. A reunião cita url, secret, customer_id e estado ativo [09:21 Bruno] e a lista de status [09:33]. `FDD-MOD-02` |
| `webhook_outbox` | `id` (é o `event_id`), `webhookId`, `orderId`, `eventType`, `payload` (Json, snapshot), `status` (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED` [09:08 Diego]), `attempts`, `nextAttemptAt`, `lastError?`, `createdAt`, `updatedAt`. Índices em `status` e `createdAt` [09:08 Diego]; **[PROPOSTA]** índice composto `(status, nextAttemptAt)`. `FDD-MOD-03` `FDD-PROP-08` |
| `webhook_dead_letter` | `id`, `outboxId`, `webhookId`, `payload`, `failureReason`, `failedAt` [09:18 Diego]; **[PROPOSTA]** `attempts`, `replayedAt?`, `replayedById?`. |
| `webhook_deliveries` | **[PROPOSTA]** `id`, `outboxId`, `webhookId`, `attempt`, `success`, `httpStatus?`, `responseBody?`, `responseTimeMs?`, `error?`, `attemptedAt`. Necessária para `GET /webhooks/:id/deliveries` [09:34 Marcos]; a reunião não definiu a tabela. `FDD-MOD-04` |

**[PROPOSTA]** Armazenamento da secret: para calcular o HMAC é preciso a secret recuperável, então ela não pode ser guardada só como hash. A reunião não discutiu cifragem em repouso; é ponto para a revisão de segurança. `FDD-PROP-06`

## 7. Matriz de erros

Padrão do projeto: classes que estendem `AppError` ou suas subclasses com código fixo, como `InsufficientStockError` (`src/shared/errors/http-errors.ts`). Prefixo `WEBHOOK_` [09:29 Larissa]. Os três primeiros códigos foram citados na reunião [09:28 Bruno]; os demais são **[PROPOSTA]**. `FDD-ERR-06`

| ID | Código | HTTP | Classe base | Quando |
| --- | --- | --- | --- | --- |
| FDD-ERR-01 | `WEBHOOK_NOT_FOUND` | 404 | `AppError` | Webhook inexistente ou removido (PATCH, DELETE, rotação, deliveries) |
| FDD-ERR-02 | `WEBHOOK_INVALID_URL` | 400 | `BadRequestError` | URL não é HTTPS [09:23 Sofia]; lançado pelo `WebhookService` (**[PROPOSTA]**, ver 5.1) |
| FDD-ERR-03 | `WEBHOOK_SECRET_REQUIRED` | 422 | `UnprocessableEntityError` | Citado em [09:28]; **[PROPOSTA]** de uso: webhook sem secret utilizável no momento do envio |
| FDD-ERR-04 | `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | `UnprocessableEntityError` | Payload acima de 64KB na inserção da outbox [09:24 Larissa] |
| FDD-ERR-05 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `AppError` | Replay de item inexistente |
| FDD-ERR-08 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | `ConflictError` | Replay repetido do mesmo item |

Erros que **não** viram resposta HTTP: falhas de entrega são registradas em `webhook_outbox.lastError` e em `webhook_deliveries`, com motivos como `WEBHOOK_DELIVERY_TIMEOUT` (10s sem resposta), `WEBHOOK_DELIVERY_HTTP_ERROR` (status não 2xx) e `WEBHOOK_DELIVERY_NETWORK_ERROR`, além de `WEBHOOK_ENDPOINT_INACTIVE` (5.5). Todos esses motivos são **[PROPOSTA]**.

Validações de Zod, erros do Prisma (`P2002`, `P2025`) e `UNAUTHORIZED`/`FORBIDDEN` já são tratados por `errorMiddleware` e `src/middlewares/auth.middleware.ts`, sem alteração [09:29 Bruno]. `FDD-ERR-07`

## 8. Estratégias de resiliência

| Aspecto | Estratégia |
| --- | --- |
| Isolamento do cliente | Envio fora da transação, em outro processo [09:04; 09:11]. `FDD-RES-01` |
| Timeout de envio | 10 segundos por chamada; estouro conta como falha [09:42 Diego]. `FDD-RES-02` |
| Retry | Backoff 1m/5m/30m/2h/12h (seção 4.3). `FDD-RES-04` |
| Falha permanente | DLQ em tabela separada e replay manual por ADMIN [09:17–09:18]. `FDD-RES-05` |
| Atomicidade | Outbox na mesma transação do status; falha de inserção desfaz tudo [09:40]. `FDD-RES-06` |
| Duplicidade | At-least-once; `X-Event-Id` estável entre retentativas e entre replays. `FDD-RES-07` |
| Crash do worker | **[PROPOSTA]** Reset de linhas `PROCESSING` antigas para `PENDING`. |
| Encerramento | `SIGINT`/`SIGTERM` terminam o ciclo em andamento e desconectam o Prisma, como em `src/server.ts`. `FDD-RES-10` |
| Ordenação | Por `created_at` com um único worker; limitação conhecida [09:13]. |
| Fallback | Não há fallback automático por e-mail (fora do escopo, [09:37]). O fallback é a DLQ com replay. `FDD-RES-03` |

## 9. Observabilidade

**Logs.** Pino, já usado em todo o projeto [09:29 Bruno]. O worker usa `logger.child({ component: 'webhook-worker' })` (**[PROPOSTA]**), pois o logger de `src/shared/logger/index.ts` tem `base.service` fixo. Eventos em snake_case, como `server_started` em `src/server.ts` (nomes **[PROPOSTA]**): `FDD-OBS-01` `FDD-PROP-10`

- `webhook_worker_started`, `webhook_worker_stopped`
- `webhook_event_enqueued` (eventId, webhookId, orderId)
- `webhook_delivery_succeeded` e `webhook_delivery_failed` (eventId, attempt, httpStatus, responseTimeMs)
- `webhook_dead_lettered` (eventId, motivo)
- `webhook_replayed` (eventId, `userId` de quem executou) — exigido pela auditoria [09:36 Sofia] `FDD-OBS-02`
- `webhook_secret_rotated` (webhookId, userId)

**[PROPOSTA]** Para que a secret não vaze em log (houve um caso de cliente vazando secret em log [09:22 Diego]), incluir o campo `secret` em `redactPaths` de `src/shared/logger/index.ts`. É a única mudança sugerida fora do módulo novo e deve ser feita na implementação, não neste documento. `FDD-OBS-03`

**Métricas.** O projeto não tem biblioteca de métricas; a reunião não discutiu o assunto. **[PROPOSTA]** Sem dependência nova nesta fase; indicadores calculáveis por consulta SQL ou por log: quantidade de eventos por status na outbox, idade do evento `PENDING` mais antigo (deve ficar abaixo de ~10s em operação normal), tamanho da DLQ não reprocessada e taxa de sucesso por tentativa. `FDD-OBS-04`

**Tracing.** Não discutido. **[PROPOSTA]** Usar `event_id` e `webhook_id` como campos de correlação em todos os logs do ciclo (inserção, envio, DLQ, replay). Tracing distribuído fica fora do escopo.

## 10. Dependências e compatibilidade

- `FDD-DEP-01` **Nenhuma infraestrutura nova**: MySQL, Prisma, Zod, Express, Pino e JWT já existentes [09:07; 09:30].
- Node `>= 20` (`package.json`): `fetch` e `AbortSignal.timeout` nativos; `crypto` nativo para UUID, HMAC e secret.
- `FDD-DEP-03` **Compatibilidade da API**: apenas rotas novas; nenhuma rota existente muda de contrato. `PATCH /orders/:id/status` mantém request e response de sucesso; ganha uma escrita extra na transação e **um novo modo de falha**: a inserção na outbox que falhar (inclusive `422 WEBHOOK_PAYLOAD_TOO_LARGE`, seção 4.1 passo 6) desfaz a mudança de status e devolve erro ao chamador.
- `FDD-DEP-04` **Migration**: aditiva (4 tabelas novas), sem alteração nas tabelas existentes.
- `FDD-DEP-05` **Deploy**: o worker é um segundo processo; mesma imagem e mesmas variáveis de ambiente. Os scripts do worker em `package.json` (desenvolvimento e produção) seguem o par `dev`/`start` existente. O script `npm run worker` é exigido [09:11 Larissa].
- `FDD-DEP-02` Prazo: 3 sprints, incluindo ao menos 2 dias úteis de revisão de segurança da Sofia antes do deploy [09:46 Larissa; 09:46 Sofia].

## 11. Critérios de aceite técnicos

1. `FDD-ACE-05` Mudança de status com webhook interessado gera exatamente uma linha de outbox por webhook, na mesma transação; sem webhook interessado, nenhuma linha.
2. `FDD-ACE-06` Falha forçada na inserção da outbox desfaz a mudança de status, o histórico e o estoque.
3. `FDD-ACE-07` Payload e headers do envio conforme 5.8; assinatura verificável por um cliente com a secret.
4. `FDD-ACE-08` Durante as 24h após a rotação, o envio é validável com a secret nova e com a anterior; depois, só com a nova.
5. `FDD-ACE-09` Resposta `2xx` marca `DELIVERED`; falha reagenda conforme 4.3; ao esgotar, o evento vai para a DLQ com motivo e timestamp.
6. `FDD-ACE-02` Replay: apenas `ADMIN` (`403` para `OPERATOR`); reinsere como `PENDING` com o mesmo `event_id`; o log registra quem executou.
7. `FDD-ACE-10` URL `http://` é rejeitada com `WEBHOOK_INVALID_URL`; payload acima de 64KB com `WEBHOOK_PAYLOAD_TOO_LARGE`.
8. `FDD-ACE-11` `GET /webhooks/:id/deliveries` devolve no máximo 100 registros com status, payload, resposta e tempo.
9. `FDD-ACE-12` O worker roda por `npm run worker`, em processo distinto da API, e encerra limpo em `SIGTERM`.
10. `FDD-ACE-01` Com o worker ativo, o tempo entre o commit da mudança de status e o envio fica abaixo de 10s no caso normal (limite do polling: 2s).
11. `FDD-ACE-03` Testes automatizados cobrindo os itens acima no padrão do diretório `tests/` (Vitest; ver `tests/orders.test.ts` e `tests/helpers/factories.ts`).
12. `FDD-ACE-04` Revisão de segurança da Sofia concluída antes do deploy [09:46 Sofia].

## 12. Riscos e mitigação

| ID | Risco | Mitigação |
| --- | --- | --- |
| FDD-RISK-01 | `changeStatus` mais pesado por mais uma escrita, e payload gerado dentro da transação | Escrita única por webhook interessado; payload enxuto, sem `items` [09:43]. |
| FDD-RISK-02 | Evento duplicado chega ao cliente | Esperado (at-least-once); `X-Event-Id` estável; documentação destacada no portal [09:26 Marcos]. |
| FDD-RISK-03 | Retry entrega eventos do mesmo pedido fora de ordem | Limitação conhecida (seção 4.2). Clientes devem se apoiar em `timestamp`/`to_status`. Sem garantia global [09:14 Marcos]. |
| FDD-RISK-04 | Perda de ordenação ao escalar workers | Documentada; opções futuras: particionar por `order_id` ou lock pessimista [09:13 Diego]. |
| FDD-RISK-05 | Vazamento de secret | Secret por endpoint, rotação com grace de 24h, redação em log (proposta) e revisão de segurança. |
| FDD-RISK-06 | Secret guardada de forma recuperável | Ponto para a revisão da Sofia; cifragem em repouso não definida. |
| FDD-RISK-07 | Outbox cresce sem arquivamento | Índices em status e `created_at` [09:08]; arquivamento tratado em feature futura. |
| FDD-RISK-08 | Worker cai com evento em `PROCESSING` | Recuperação por reset de linhas antigas (**[PROPOSTA]**), com possível reenvio aceito. |
| FDD-RISK-09 | Cliente sobrecarregado por rajadas | Sem rate limiting nesta fase; "observar e decidir depois" [09:39 Larissa]. |
| FDD-RISK-10 | **Bloqueio entre clientes:** o loop é sequencial e o timeout é de 10s por chamada; um endpoint sem resposta atrasa, em até 10s por evento, os eventos seguintes do lote, inclusive de outros clientes, e pode estourar a meta de menos de 10s | **[PROPOSTA]** a decidir na revisão: (a) enviar em paralelo, com limite de concorrência, eventos de webhooks diferentes, mantendo a ordem por `order_id`; (b) reduzir o tamanho do lote. A opção (a) tensiona o worker único do [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) (continua um processo, com concorrência interna). A meta de 10s vale "no caso normal" (PRD-OBJ-01). Sem decisão na reunião; observar a idade do evento `PENDING` mais antigo (seção 9). |
| FDD-RISK-11 | Prazo apertado (fim de novembro) | Escopo limitado ao fechado em reunião; revisão de segurança agendada com antecedência [09:46–09:47]. |
| FDD-RISK-12 | Propostas não validadas (prefixo `/api/v1`, rota de rotação, tabela de entregas, assinatura dupla) | Marcadas neste documento; validar na sessão de revisão de Larissa, Bruno e Diego [09:50 Larissa]. |

## 13. Integração com o sistema existente

| Arquivo | Como o módulo de webhooks se integra |
| --- | --- |
| `src/modules/orders/order.service.ts` | `changeStatus` ganha a chamada `publishWebhookEvent(tx, order, from, to)` dentro da transação, depois de `tx.orderStatusHistory.create` e antes da releitura `refreshed`. Usa o `from` e o `to` já calculados. `create` não é alterado. O tipo `TxClient = Prisma.TransactionClient` já existe e é o tipo do `tx` recebido. `FDD-INT-01` |
| `src/modules/orders/order.status.ts` | Os valores aceitos em `events` são os do enum `OrderStatus`, o mesmo usado por `canTransition`. O filtro compara com `to`. Nenhuma alteração. `FDD-INT-02` |
| `prisma/schema.prisma` | Recebe os modelos novos (seção 6), no padrão de `User`, `Order` e `OrderStatusHistory`. Uma migration nova ao lado de `prisma/migrations/20260519182739_init/`. `FDD-INT-03` |
| `src/app.ts` | `buildControllers` instancia `WebhookRepository`, `WebhookService` e `WebhookController` com a mesma injeção manual dos demais módulos e os devolve no objeto `Controllers`. `OrderService` continua com `(orders, prisma)`; a publicação não exige repository injetado [09:41 Diego]. `FDD-INT-04` |
| `src/routes/index.ts` | Novo `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))` e o tipo `Controllers` ganha `webhooks`. O replay fica sob `/admin/webhooks` (**[PROPOSTA]** de montagem). `FDD-INT-05` |
| `src/shared/errors/http-errors.ts` e `app-error.ts` | Classes `WebhookNotFoundError`, `WebhookInvalidUrlError` e as demais da seção 7, derivadas de `AppError`, `BadRequestError`, `ConflictError` ou `UnprocessableEntityError`, seguindo o padrão de `InsufficientStockError`. `FDD-INT-06` |
| `src/middlewares/error.middleware.ts` | Sem alteração: já serializa `AppError`, `ZodError` e erros do Prisma [09:29 Bruno]. |
| `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas; `requireRole('ADMIN')` no replay [09:36 Larissa]. O `requireRole` já é usado em `src/modules/users/user.routes.ts` (`GET /users/:id`); o replay o reaproveita, sem alterá-lo. `FDD-INT-07` |
| `src/middlewares/validate.middleware.ts` | Schemas Zod do módulo (`webhook.schemas.ts`, novo) passam por `validate({ params, query, body })`, como em `order.routes.ts` e `customer.routes.ts`. `FDD-INT-08` |
| `src/server.ts` | Modelo para `src/worker.ts` (novo): bootstrap, log de início, handlers de `SIGINT`/`SIGTERM`, `prisma.$disconnect()`. |
| `src/config/database.ts` | `createPrismaClient`/`prisma` são reaproveitados; no processo do worker resultam numa instância separada da API, com a mesma `DATABASE_URL` [09:30 Bruno]. `FDD-INT-09` |
| `src/shared/logger/index.ts` | Mesmo logger Pino; `child` para o worker. Possível inclusão de `secret` em `redactPaths`. |
| `package.json` | Novo script `worker`, ao lado de `dev` e `start`. `FDD-INT-10` |

**Estrutura de arquivos do módulo** (todos novos) [09:27 Bruno; 09:28 Bruno]:

```text
src/worker.ts
src/modules/webhooks/
  webhook.controller.ts
  webhook.service.ts
  webhook.repository.ts
  webhook.routes.ts
  webhook.schemas.ts
  webhook.publisher.ts      (publishWebhookEvent; nome proposto)
  webhook.processor.ts      (ou webhook.worker.ts; não decidido)
```
