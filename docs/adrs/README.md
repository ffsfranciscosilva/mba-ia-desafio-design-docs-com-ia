# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) do projeto.
Cada decisão arquitetural relevante é registrada em um arquivo individual.

## Convenção de nomes

`ADR-NNN-titulo-em-kebab-case.md`, com `NNN` sequencial de três dígitos (por exemplo `ADR-001-outbox-transacional-no-mysql.md`).

## Estrutura de cada ADR

Status, Contexto, Decisão, Alternativas Consideradas, Consequências (positivas e negativas) e Referências.

## Índice

| ADR | Título | Status |
|-----|--------|--------|
| [ADR-001](ADR-001-outbox-transacional-no-mysql.md) | Outbox transacional no MySQL para publicação de eventos de webhook | Aceito |
| [ADR-002](ADR-002-worker-separado-com-polling.md) | Worker em processo separado com polling de 2 segundos | Aceito |
| [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff exponencial e DLQ em tabela separada | Aceito (contagem de tentativas a confirmar) |
| [ADR-004](ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period | Aceito |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com `X-Event-Id` para deduplicação no cliente | Aceito |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto no módulo de webhooks | Aceito |
| [ADR-007](ADR-007-payload-renderizado-na-insercao-da-outbox.md) | Payload renderizado (snapshot) gravado na outbox no momento da inserção | Aceito |
