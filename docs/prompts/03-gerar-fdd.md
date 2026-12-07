# Prompt 03 — FDD

**Etapa:** 3 de 6 (ADRs → RFC → FDD → PRD → Tracker → README)
**Saída esperada:** `docs/FDD.md`.
**Entradas:** `TRANSCRICAO.md`, `docs/adrs/`, `docs/RFC.md` e o código existente (somente leitura).

## Prompt

```text
Você é um engenheiro sênior escrevendo o FDD (Feature Design Document) em português do Sistema de
Webhooks de Notificação de Pedidos. O leitor é um desenvolvedor que vai pegar o documento e começar a
codar. Este é o documento mais profundo do pacote: fala em implementação.

FONTES (únicas permitidas)
- TRANSCRICAO.md.
- docs/adrs/ADR-001..007 e docs/RFC.md: referencie-os, não repita a argumentação das decisões.
- Código real, lido antes de citar: prisma/schema.prisma, src/modules/orders/order.service.ts,
  src/modules/orders/order.status.ts, src/shared/errors/, src/middlewares/, src/routes/index.ts,
  src/app.ts, src/server.ts, src/config/, src/shared/logger/index.ts, package.json.

SEÇÕES OBRIGATÓRIAS
1. Contexto e motivação técnica
2. Objetivos técnicos
3. Escopo e exclusões
4. Fluxos detalhados: (a) criação do evento na outbox, (b) processamento pelo worker, (c) retry, (d) DLQ e replay
5. Contratos públicos: pelo menos 4 endpoints HTTP, cada um com request e response de exemplo,
   headers, status codes e semântica; mais o contrato da chamada de saída ao cliente (payload e headers)
6. Matriz de erros previstos com códigos no padrão WEBHOOK_*
7. Estratégias de resiliência (timeouts, retries, backoff, fallback)
8. Observabilidade (métricas, logs, tracing)
9. Dependências e compatibilidade
10. Critérios de aceite técnicos
11. Riscos e mitigação
12. Integração com o sistema existente: nomear pelo menos 4 caminhos reais de arquivo e descrever
    como o módulo de webhooks se integra a cada um.

REGRAS
- Todo item vem da transcrição (cite [hh:mm]) ou do código (cite o caminho). O que NÃO está na
  reunião mas é necessário para implementar deve aparecer marcado como [PROPOSTA], com justificativa,
  para revisão. Nunca apresente proposta como decisão tomada.
- Não contradiga os ADRs nem o RFC. Se uma proposta tensionar uma decisão, sinalize.
- Itens descartados ou adiados (e-mail em falha, rate limiting, dashboard, arquivamento,
  multi-worker, exactly-once, inbound) ficam em "exclusões", nunca como requisito.
- Os caminhos de arquivo que já existem devem existir de fato; arquivos novos devem ser rotulados
  como "novo".
- Os nomes de rota da reunião não trazem prefixo; o código monta a API em /api/v1. Registre essa
  decisão como proposta.
- Não altere nada fora de docs/.
```

## Critérios de verificação da etapa

Marcados com base na auditoria de `docs/REVISAO.md` (2ª auditoria, commit `96367d7`; evidências e verificações por script na seção 6 do relatório).

- [x] As 12 seções obrigatórias presentes.
- [x] Pelo menos 4 endpoints com request/response, headers e status codes.
- [x] Matriz de erros com códigos `WEBHOOK_*`.
- [x] Seção "Integração com o sistema existente" com pelo menos 4 caminhos reais.
- [x] Tudo que não vem da reunião está marcado `[PROPOSTA]`.
- [x] Nenhum item descartado/adiado aparece como requisito.
- [x] Nenhuma alteração fora de `docs/`.
