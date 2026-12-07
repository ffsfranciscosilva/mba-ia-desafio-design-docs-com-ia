# ADR-001 — Outbox transacional no MySQL para publicação de eventos de webhook

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (quinta-feira, 09:00)

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) querem ser notificados quando o status de um pedido muda. Hoje eles consultam `GET /orders` repetidamente. O requisito é entrega abaixo de 10 segundos.

A mudança de status ocorre em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de `prisma.$transaction`. Essa transação já atualiza `orders`, insere em `order_status_history` e ajusta o estoque dos produtos. É preciso garantir que não exista status alterado sem evento, nem evento sem status alterado.

## Decisão

Adotar o padrão **outbox** no MySQL existente. Na mesma transação que muda o status, o sistema insere uma linha na tabela `webhook_outbox`. Se a transação fizer rollback, o evento some junto. Se a inserção na outbox falhar, a mudança de status também sofre rollback. Um worker separado (ver [ADR-002](ADR-002-worker-separado-com-polling.md)) lê a tabela e faz as chamadas HTTP.

A tabela terá índices no campo de status (pendente, processando, falhou, entregue) e em `created_at`. O worker lê apenas os pendentes, em lotes pequenos.

A inserção é filtrada: se nenhum webhook do customer quer aquele status, a linha não é criada.

## Alternativas Consideradas

- **Chamada HTTP síncrona dentro do service de orders.** Rejeitada. Um cliente lento travaria mudanças de status de outros pedidos. Se o cliente estivesse fora do ar, não haveria resposta aceitável (rollback da mudança de status "não dá").
- **Redis Streams ou outra fila.** Rejeitada. Exigiria subir mais infraestrutura.
- **Redis Cluster.** Rejeitada como overengineering para um time pequeno.
- **Trigger no banco para acionar o worker.** Tratada em [ADR-002](ADR-002-worker-separado-com-polling.md): trigger em MySQL só executa SQL e não notifica processo externo.

## Consequências

### Positivas
- Atomicidade: se a transação principal commitou, o evento foi registrado. Não há inconsistência possível.
- Nenhuma infraestrutura nova além do MySQL já em uso.
- Falha ou lentidão do cliente não afeta a mudança de status.
- Filtrar na inserção economiza linhas na tabela.

### Negativas
- A tabela cresce e depende de índices. O arquivamento de linhas entregues (cerca de 30 dias) foi explicitamente deixado fora do escopo desta feature.
- O `changeStatus` ganha uma escrita a mais dentro de uma transação que já é pesada.
- A latência passa a depender do intervalo de polling.

## Referências

- Transcrição: [09:03] Larissa, [09:04] Bruno, [09:06] Diego, [09:07] Larissa e Diego, [09:08] Diego e Larissa, [09:34] Bruno, [09:40] Bruno, [09:41] Diego.
- Código: `src/modules/orders/order.service.ts` (método `changeStatus`).
