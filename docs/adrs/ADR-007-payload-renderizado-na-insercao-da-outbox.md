# ADR-007 — Payload renderizado (snapshot) gravado na outbox no momento da inserção

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (quinta-feira, 09:00)

## Contexto

Entre a inserção do evento na outbox e o envio pelo worker pode passar tempo, principalmente em caso de retry (até cerca de 15 horas, ver [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)). Nesse intervalo o pedido pode mudar de novo. É preciso decidir se a outbox guarda só o `order_id`, renderizando o payload na hora do envio, ou o payload já pronto.

## Decisão

A outbox armazena o **payload já renderizado**, montado na inserção, dentro da transação do `changeStatus`. O evento reflete o estado do pedido no momento em que o status mudou. O worker apenas envia o que está gravado.

O conteúdo do payload (campos e headers) está descrito no FDD. O limite de 64KB e o erro quando ultrapassado são requisitos não funcionais, não parte desta decisão.

## Alternativas Consideradas

- **Guardar apenas `order_id` e renderizar no envio.** Rejeitada: se o pedido mudar depois, o evento deixaria de refletir o estado da mudança original e geraria "caso esquisito".

## Consequências

### Positivas
- O evento é fiel ao momento da mudança, mesmo após retries longos.
- O worker não precisa consultar pedidos para montar o envio.
- O payload gravado serve de evidência para debug e vai junto para a DLQ ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)).

### Negativas
- Aumenta o tamanho das linhas da outbox.
- O payload é montado dentro da transação de `changeStatus`, somando trabalho a ela.
- Uma correção posterior no formato do payload não alcança eventos já gravados.

## Referências

- Transcrição: [09:43] Diego, [09:51] Bruno, [09:52] Larissa, Diego e Bruno.
- Código: `src/modules/orders/order.service.ts` (`changeStatus`).
