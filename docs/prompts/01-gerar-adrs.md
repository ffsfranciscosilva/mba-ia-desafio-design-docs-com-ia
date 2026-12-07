# Prompt 01 — ADRs

**Etapa:** 1 de 6 (ADRs → RFC → FDD → PRD → Tracker → README)
**Saída esperada:** `docs/adrs/ADR-NNN-titulo-em-kebab-case.md` (um arquivo por decisão) e índice em `docs/adrs/README.md`.
**Entradas:** `TRANSCRICAO.md` e o código existente em `src/` e `prisma/` (somente leitura).

## Prompt

```text
Você é um engenheiro de software sênior escrevendo ADRs (Architectural Decision Records)
em português para o sistema de Webhooks de Notificação de Pedidos (outbound) de um OMS em produção.

FONTES (únicas permitidas)
- TRANSCRICAO.md: reunião técnica com Larissa, Marcos, Bruno, Diego e Sofia.
- Código existente: src/modules/orders/order.service.ts, src/server.ts, src/app.ts,
  src/shared/errors/, src/middlewares/, prisma/schema.prisma.
Não invente decisões, números ou nomes de arquivos que não estejam nessas fontes.

TAREFA
Gere um ADR por decisão arquitetural FECHADA na reunião. Decisões a cobrir:
1. Outbox transacional no MySQL (no lugar de chamada síncrona, Redis Streams ou Redis Cluster).
2. Worker em processo separado, com polling de 2s (limitação conhecida de ordenação por order_id).
3. Retry com backoff exponencial (5 tentativas: 1m/5m/30m/2h/12h) e DLQ em tabela separada com replay manual por ADMIN.
4. Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h.
5. Entrega at-least-once com X-Event-Id para deduplicação no cliente.
6. Reuso dos padrões do projeto (módulo em src/modules/webhooks, AppError, prefixo WEBHOOK_, Pino, error middleware, Zod, UUID).
7. Payload renderizado (snapshot) gravado na outbox no momento da inserção.

FORMATO DE CADA ADR (seções obrigatórias, nesta ordem)
# ADR-NNN — Título
- Status (Aceito) e Data da reunião de origem
## Contexto
## Decisão
## Alternativas Consideradas  (cada uma com o motivo da rejeição)
## Consequências  (### Positivas e ### Negativas)
## Referências  (timestamps [hh:mm] da transcrição e arquivos reais do código)

REGRAS
- Um ADR = uma decisão. Detalhes de implementação (colunas, SQL, payloads completos) ficam para o FDD.
- Pelo menos um ADR deve referenciar código existente por caminho de arquivo.
- NÃO transforme em decisão o que foi descartado ou adiado: e-mail em falha, rate limiting de saída
  ("observar e decidir depois"), dashboard, arquivamento após 30 dias, escala multi-worker, exactly-once,
  webhooks inbound. Cite-os apenas como alternativa rejeitada ou limitação, quando fizer sentido.
- HTTPS obrigatório e limite de 64KB são requisitos, não ADRs (ver 09:23 e 09:24).
- Quando algo não foi definido na reunião, escreva "não definido na reunião" em vez de preencher.
- Nome do arquivo: ADR-NNN-titulo-em-kebab-case.md (NNN com 3 dígitos, a partir de 001).
- Atualize docs/adrs/README.md com um índice (número, título, status) e a convenção de nomes.
```

## Critérios de verificação da etapa

Marcados com base na auditoria de `docs/REVISAO.md` (2ª auditoria, commit `96367d7`; evidências e verificações por script na seção 6 do relatório).

- [x] Todas as 5 seções obrigatórias em cada ADR.
- [x] Pelo menos 5 das 6 decisões do desafio cobertas (aqui: 7 ADRs).
- [x] Pelo menos 1 ADR referencia código existente por caminho real.
- [x] Nenhum item descartado/adiado aparece como decisão.
- [x] Timestamps citados existem em `TRANSCRICAO.md`.
- [x] Nenhuma alteração fora de `docs/`.
