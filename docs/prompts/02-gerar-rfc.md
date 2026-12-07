# Prompt 02 — RFC

**Etapa:** 2 de 6 (ADRs → RFC → FDD → PRD → Tracker → README)
**Saída esperada:** `docs/RFC.md` (2 a 4 páginas).
**Entradas:** `TRANSCRICAO.md`, os ADRs em `docs/adrs/` e o código existente (somente leitura).

## Prompt

```text
Você é um tech lead redigindo um RFC em português, para submeter à equipe, sobre o Sistema de
Webhooks de Notificação de Pedidos (outbound) de um OMS em produção.

FONTES (únicas permitidas)
- TRANSCRICAO.md (reunião com Larissa, Marcos, Bruno, Diego e Sofia).
- Os ADRs 001 a 007 em docs/adrs/ (já produzidos; o RFC os referencia, não os reescreve).
- Código existente, somente para citar pontos de integração: src/modules/orders/order.service.ts,
  src/server.ts, src/middlewares/auth.middleware.ts, src/shared/errors/.
Não invente decisões, números ou arquivos.

ALTURA DO DOCUMENTO
O RFC responde "o que propomos, por quê, e o que ainda está em aberto". Opera em nível de arquitetura,
tem 2 a 4 páginas e fala em decisão. NÃO desça ao nível do FDD: sem DDL, sem schema de colunas,
sem payloads completos, sem matriz de erros, sem fluxo passo a passo do código.

SEÇÕES OBRIGATÓRIAS (nesta ordem)
1. Metadados: autor, status, data, revisores (use os participantes da reunião).
2. Resumo executivo (TL;DR).
3. Contexto e problema.
4. Proposta técnica: visão geral da solução e um diagrama de componentes em ASCII ou mermaid.
5. Alternativas consideradas: pelo menos 2 alternativas reais discutidas e descartadas na reunião,
   cada uma com o trade-off que levou ao descarte.
6. Questões em aberto: pelo menos 2 pontos levantados na reunião e não decididos ou adiados.
7. Impacto e riscos.
8. Decisões relacionadas: links para os ADRs.

REGRAS
- Cada afirmação relevante cita o timestamp [hh:mm] da transcrição ou o arquivo de código.
- Itens descartados ou adiados (e-mail em falha, rate limiting de saída, dashboard, arquivamento
  após 30 dias, escala multi-worker, exactly-once, webhooks inbound) NÃO são requisitos da proposta.
  Entram em "fora do escopo" ou em "questões em aberto", conforme o caso.
- Separe com clareza, em "Questões em aberto", o que foi levantado na reunião do que é lacuna
  identificada na análise (não discutida na reunião). Rotule as lacunas como tal.
- Não repita o conteúdo dos ADRs: resuma a decisão em uma linha e linke.
- Quando algo não foi definido na reunião, escreva "não definido na reunião".
```

## Critérios de verificação da etapa

Marcados com base na auditoria de `docs/REVISAO.md` (2ª auditoria, commit `96367d7`; evidências e verificações por script na seção 6 do relatório).

- [x] Todas as 8 seções obrigatórias presentes.
- [x] Pelo menos 2 alternativas, cada uma com trade-off.
- [x] Pelo menos 2 questões em aberto vindas da reunião.
- [x] Pelo menos 2 links para ADRs existentes.
- [x] Sem detalhe de implementação que pertença ao FDD.
- [x] Nenhum item descartado/adiado aparece como requisito.
- [x] Nenhuma alteração fora de `docs/`.
