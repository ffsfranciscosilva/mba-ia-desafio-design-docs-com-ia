# Prompt 04 — PRD

**Etapa:** 4 de 6 (ADRs → RFC → FDD → PRD → Tracker → README)
**Saída esperada:** `docs/PRD.md`.
**Entradas:** `TRANSCRICAO.md`, `docs/RFC.md`, `docs/FDD.md`, `docs/adrs/` e o código existente (somente leitura).

## Prompt

```text
Você é um product manager técnico escrevendo o PRD em português do Sistema de Webhooks de Notificação
de Pedidos. O leitor é de produto e negócio: responde "por que e o quê?". Não responde "como".

FONTES (únicas permitidas)
- TRANSCRICAO.md (principalmente as falas de Marcos, o PM, e os requisitos funcionais de 09:31 a 09:37).
- docs/RFC.md e docs/FDD.md para consistência. NÃO copie deles: o PRD não traz tabelas, colunas,
  algoritmos, nomes de classe, caminhos de arquivo nem detalhe de fluxo interno.
- Código existente, apenas para fundamentar fatos do produto (por exemplo, os status possíveis do pedido).

SEÇÕES OBRIGATÓRIAS (nesta ordem)
1. Resumo e contexto da feature
2. Problema e motivação
3. Público-alvo e cenários de uso
4. Objetivos e métricas de sucesso (pelo menos 1 objetivo com métrica e meta quantitativa)
5. Escopo: incluso e fora de escopo (pelo menos 2 itens explicitamente descartados ou adiados)
6. Requisitos funcionais (pelo menos 8, discutidos na reunião, com ID PRD-FR-NN)
7. Requisitos não funcionais (ID PRD-NFR-NN)
8. Decisões e trade-offs principais (resumo em linguagem de produto, com link para o ADR)
9. Dependências
10. Riscos e mitigação (pelo menos 2, cada um com probabilidade, impacto e mitigação)
11. Critérios de aceitação
12. Estratégia de testes e validação

REGRAS
- Cada requisito cita o timestamp [hh:mm] de origem. Nada de requisito sem origem.
- Metas quantitativas só se tiverem origem na reunião (por exemplo, "abaixo de 10 segundos").
  Qualquer meta derivada deve ser rotulada como derivada, com a explicação.
- Probabilidade e impacto dos riscos são avaliações de quem elabora, não decisões da reunião: rotule assim.
- Itens descartados/adiados (e-mail em falha, rate limiting, dashboard, arquivamento, multi-worker,
  exactly-once, inbound) aparecem só em "fora de escopo" ou como ponto em aberto.
- Não contradiga RFC, FDD nem ADRs.
- Não altere nada fora de docs/.
```

## Critérios de verificação da etapa

Marcados com base na auditoria de `docs/REVISAO.md` (2ª auditoria, commit `96367d7`; evidências e verificações por script na seção 6 do relatório).

- [x] As 12 seções obrigatórias presentes.
- [x] Pelo menos 8 requisitos funcionais, todos com origem na reunião.
- [x] Pelo menos 1 objetivo com métrica e meta quantitativa.
- [x] Pelo menos 2 itens descartados/adiados em "Fora de escopo".
- [x] Pelo menos 2 riscos com probabilidade, impacto e mitigação.
- [x] Sem detalhe de implementação que pertença ao FDD.
- [x] Nenhuma alteração fora de `docs/`.
