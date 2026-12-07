# ADR-005 — Entrega at-least-once com `X-Event-Id` para deduplicação no cliente

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (quinta-feira, 09:00)

## Contexto

Com retry ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)) e envio por worker separado, pode acontecer de o cliente receber o mesmo evento mais de uma vez, por exemplo quando a resposta se perde ou estoura o timeout, mas o cliente já processou a chamada. É preciso definir a garantia de entrega e como o cliente distingue eventos repetidos.

## Decisão

- A garantia é **at-least-once**: o mesmo evento pode chegar duas vezes, e o cliente deve estar preparado.
- Cada evento recebe um **UUID gerado no momento em que entra na outbox**, enviado no header `X-Event-Id`. O identificador é único por evento.
- A **deduplicação é responsabilidade do cliente**, usando o `event_id`.
- A equipe de produto documentará isso de forma destacada no portal de desenvolvedores.

## Alternativas Consideradas

- **Exactly-once.** Rejeitada: exigiria coordenação dos dois lados e seria muito mais complexa.
- **Deduplicação feita pela plataforma.** Não adotada: a decisão foi transferir a responsabilidade ao cliente, como Stripe e GitHub fazem.

## Consequências

### Positivas
- Simplicidade de implementação e de operação.
- Segue um padrão de mercado conhecido pelos clientes.
- At-least-once com `event_id` resolve a maior parte dos casos (a reunião estimou 99%).

### Negativas
- A responsabilidade passa para o cliente, que precisa implementar a deduplicação.
- Entregas duplicadas são esperadas e precisam ser comunicadas na documentação.
- Sem garantia de ordenação global (ver [ADR-002](ADR-002-worker-separado-com-polling.md)).

## Referências

- Transcrição: [09:24] Diego, [09:25] Bruno, Diego e Sofia, [09:26] Marcos e Larissa, [09:44] Diego.
