# Relatório Técnico de Revisão do Pacote de Design Docs (2ª auditoria)

- **Data:** 2026-12-07
- **Commit auditado:** `96367d7` (correções aplicadas sobre a 1ª auditoria)
- **Auditoria anterior:** commit `544b841` (REPROVADO: 2 falhas críticas, 3 maiores, 12 menores, placar 78/102). Esse relatório permanece no histórico do git (`git show 544b841:docs/REVISAO.md`).
- **Escopo:** `README.md`, `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md`, `docs/TRACKER.md`, `docs/adrs/` (7 ADRs + índice) e `docs/prompts/01` a `07`. Fontes de verdade: `TRANSCRICAO.md` e o código em `src/`, `prisma/`, `tests/`.
- **Método:** todas as verificações automáticas foram refeitas do zero sobre o texto atual (seção 6); os documentos alterados foram relidos; 18 afirmações novas ou alteradas foram conferidas contra a transcrição e as 232 referências "hh:mm Nome" foram conferidas por script. Critérios em três camadas: enunciado original (`git show 35d2815^:README.md`), prompts 01 a 07 e consistência cruzada. Em conflito, vale o enunciado.
- **Convenção:** `[X]` cumprido, com evidência. `[ ]` violado ou ausente, com justificativa. Cumprimento parcial conta como `[ ]`. Severidade: CRÍTICA (reprova critério obrigatório ou fabrica fato), MAIOR (contradição, duplicação relevante ou item sem origem), MENOR (forma e polimento).

---

## 1. Veredito executivo

**VEREDITO: APROVADO COM RESSALVAS.** Nenhum critério de aceite obrigatório do enunciado está violado. As 2 falhas críticas e as 3 maiores da 1ª auditoria foram corrigidas e verificadas. Restam 3 falhas MENORES de polimento e 3 pendências que dependem de decisão humana, não de edição de texto.

**Placar geral:** **100 de 103 itens cumpridos (97.1%); 3 itens violados ou ausentes** (1ª auditoria: 78 de 102, 76,5%).

| Bloco | Cumpridos / total |
| --- | --- |
| 2.1 Estrutura e escopo | 6 / 6 |
| 2.2 PRD | 15 / 15 |
| 2.3 RFC | 16 / 16 |
| 2.4 FDD | 18 / 18 |
| 2.5 ADRs | 13 / 13 |
| 2.6 Tracker | 10 / 12 |
| 2.7 README e prompts | 8 / 9 |
| 2.8 Consistência geral | 2 / 2 |
| 3. Auditorias transversais (a a l) | 12 / 12 |

**Falhas por severidade (distintas):** CRÍTICA 0 · MAIOR 0 · MENOR 3. Na 1ª auditoria eram 2 · 3 · 12.

**Falhas que restam**
1. **[MENOR] IDs do Tracker só em parte navegáveis a partir dos documentos (F-N1).** 90 de 231 IDs de linhas não-ADR aparecem no documento de origem (eram 31 de 155).
2. **[MENOR] Granularidade do Tracker nos ADRs (F-N2).** O Tracker cobre 12 de 21 alternativas e 5 de 23 consequências negativas dos ADRs. O critério global de 80% passa; o detalhe fino dos ADRs não.
3. **[MENOR] Checklists dos prompts 01 a 04 e 06 sem marcação (F-N3).** Só o prompt 05 registra o resultado da própria verificação.

**Pendências que dependem de decisão humana** (os documentos já as sinalizam como proposta ou questão em aberto):
- Contagem de "5 tentativas": envio inicial + 5 reenvios, ou 5 envios no total. Está no RFC como Q11. Precisa de Larissa e Diego.
- Onde nasce `WEBHOOK_INVALID_URL`: no `WebhookService` (proposta atual) ou no Zod com `VALIDATION_ERROR` (alternativa descrita no FDD §5.1).
- Mitigação do bloqueio entre clientes (FDD-RISK-10): concorrência limitada ou lote menor.

**Pontos fortes verificados:** 355 timestamps citados existem na transcrição; 232 pares "hh:mm Nome" têm o falante correto; 64 links relativos resolvem; nenhum arquivo fora de `docs/` e `README.md` foi alterado; nenhum item descartado ou adiado virou requisito; cobertura do Tracker de 88,8% (era cerca de 65%).

---

## 2. Checklists por documento

### 2.1 Estrutura do entregável e escopo (Enunciado)

- [X] `README.md` substituído pelo processo de produção — Origem: Enunciado req. 6 — Evidência: `README.md:1`; enunciado preservado no git.
- [X] `TRANSCRICAO.md` não alterada — Origem: Enunciado — Evidência: `git diff e7f6311..HEAD -- TRANSCRICAO.md` vazio (V3).
- [X] `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md`, `docs/TRACKER.md` existem — Origem: Enunciado — Evidência: V1.
- [X] `docs/adrs/` tem de 5 a 8 arquivos `ADR-NNN-titulo-em-kebab-case.md` — Origem: Enunciado req. 4 — Evidência: 7 arquivos no padrão (V2).
- [X] Nenhuma alteração em `src/`, `prisma/`, `tests/` ou configuração — Origem: Enunciado — Evidência: `git diff --name-only e7f6311..HEAD` fora de `docs/` lista só `README.md` (V3).
- [X] Todos os documentos em Markdown — Origem: Enunciado — Evidência: extensão `.md`.

### 2.2 PRD (`docs/PRD.md`)

- [X] Arquivo existe e está em Markdown — Origem: Enunciado — Evidência: V1.
- [X] Contém as 12 seções obrigatórias, na ordem — Origem: Enunciado req. 1; Prompt 04 — Evidência: V4.
- [X] Pelo menos 8 requisitos funcionais discutidos na reunião, com ID e timestamp — Origem: Enunciado; Prompt 04 — Evidência: 15 FR com `[hh:mm]` (V5).
- [X] Pelo menos 1 objetivo com métrica e meta quantitativa — Origem: Enunciado; Prompt 04 — Evidência: PRD-OBJ-01, "menos de 10 segundos", [09:02 Marcos].
- [X] "Fora de escopo" lista pelo menos 2 itens descartados ou adiados — Origem: Enunciado; Prompt 04 — Evidência: 7 itens, agora com IDs `PRD-OOS-01` a `07`.
- [X] "Riscos" tem pelo menos 2 riscos com probabilidade, impacto e mitigação — Origem: Enunciado; Prompt 04 — Evidência: 8 riscos com IDs `PRD-RISK-01` a `08` e as 3 colunas.
- [X] Probabilidade e impacto rotulados como avaliação do autor — Origem: Prompt 04 — Evidência: nota antes da tabela de riscos; o novo PRD-RISK-08 segue o mesmo regime.
- [X] Requisitos não funcionais com ID `PRD-NFR-NN` — Origem: Prompt 04 — Evidência: 12 NFR (V5).
- [X] Decisões e trade-offs em linguagem de produto, com link para o ADR — Origem: Prompt 04 — Evidência: seção 8 (6 linhas, links para ADR-001 a 007).
- [X] Itens descartados ou adiados só em "fora de escopo", risco ou ponto em aberto — Origem: Prompt 04 — Evidência: auditoria (b).
- [X] Metas quantitativas derivadas rotuladas como derivadas — Origem: Prompt 04 — Evidência: PRD-OBJ-02 e PRD-OBJ-04 trazem "Derivada" com a explicação (corrige F-N anterior sobre PRD-OBJ-04).
- [X] Sem detalhe de implementação (classes, caminhos, fluxo interno) — Origem: Prompt 04 — Evidência: V10; `tests/`, `customer_id` e `order.status_changed` removidos. Restam `GET /orders`, que é a rota que os clientes consultam hoje [09:00 Marcos], isto é, um fato do problema.
- [X] Nenhuma interpretação apresentada como decisão fechada — Origem: Prompt 04 e auditoria (c) — Evidência: PRD-FR-09 traz "Leitura a confirmar" com remissão ao Q11 do RFC e ao ADR-003; a linha de §8 também.
- [X] Não contradiz RFC, FDD nem ADRs nos números e nomes — Origem: Prompt 04 — Evidência: V9.
- [X] Nenhuma alteração fora de `docs/` no commit da etapa — Origem: Prompt 04 — Evidência: `git show --name-status 17debcc`.

### 2.3 RFC (`docs/RFC.md`)

- [X] Arquivo existe e está em Markdown — Origem: Enunciado — Evidência: V1.
- [X] Contém as 8 seções obrigatórias — Origem: Enunciado req. 2; Prompt 02 — Evidência: V4.
- [X] Metadados completos (autor, status, data, revisores), com revisores = participantes — Origem: Enunciado req. 2; Prompt 02 — Evidência: `RFC.md:9` traz "2026-12-07 (submissão do RFC)" e explica que a transcrição não informa o dia da reunião.
- [X] "Alternativas consideradas" lista pelo menos 2 alternativas com trade-off — Origem: Enunciado; Prompt 02 — Evidência: 6 alternativas, IDs `RFC-ALT-01` a `06`.
- [X] "Questões em aberto" lista pelo menos 2 pontos levantados na reunião e não decididos ou adiados — Origem: Enunciado; Prompt 02 — Evidência: itens 1 a 6.
- [X] Lacunas da análise separadas e rotuladas — Origem: Prompt 02 — Evidência: itens 7 a 11 sob "Lacunas identificadas na análise".
- [X] "Questões em aberto" cobre as ambiguidades que dependem dos revisores — Origem: Prompt 02 e auditoria (c) — Evidência: nova Q11 "Contagem de '5 tentativas'" com as duas leituras e o impacto (corrige F-03).
- [X] Referencia, com link, pelo menos 2 ADRs — Origem: Enunciado; Prompt 02 — Evidência: 7 links que resolvem (V6).
- [X] Tem entre 2 e 4 páginas — Origem: Enunciado; Prompt 02 — Evidência: 1.783 palavras (V8), cerca de 3,5 páginas.
- [X] Inclui diagrama de componentes — Origem: Prompt 02 — Evidência: bloco `mermaid` em §4.
- [X] Sem detalhe que pertença ao FDD — Origem: Enunciado; Prompt 02 — Evidência: V10 (sem DDL, colunas, payloads completos ou matriz de erros).
- [X] Decisão dos ADRs resumida em uma linha, sem repetir o conteúdo — Origem: Prompt 02 — Evidência: a linha de retry em §4 agora diz só "backoff exponencial e, esgotado, DLQ… A contagem de tentativas depende de confirmação (Q11)".
- [X] Itens descartados ou adiados não aparecem como requisito — Origem: Prompt 02 — Evidência: auditoria (b).
- [X] Cada afirmação relevante cita timestamp ou arquivo — Origem: Prompt 02 — Evidência: V7.
- [X] Risco de bloqueio entre clientes registrado — Origem: auditoria (k) — Evidência: `RFC-RISK-09`, com remissão a `FDD-RISK-10` (corrige F-05).
- [X] Nenhuma alteração fora de `docs/` no commit da etapa — Origem: Prompt 02 — Evidência: `git show --name-status 494fb34`.

### 2.4 FDD (`docs/FDD.md`)

- [X] Arquivo existe e está em Markdown — Origem: Enunciado — Evidência: V1.
- [X] Contém as 12 seções obrigatórias, incluindo "Integração com o sistema existente" — Origem: Enunciado req. 3; Prompt 03 — Evidência: V4 (13 seções: as 12 mais "Modelo de dados").
- [X] Fluxos detalhados cobrem criação na outbox, worker, retry e DLQ — Origem: Enunciado; Prompt 03 — Evidência: §4.1 a §4.4.
- [X] "Contratos públicos" tem pelo menos 4 endpoints com payload de exemplo e status codes — Origem: Enunciado; Prompt 03 — Evidência: 7 endpoints e o contrato de saída (§5.2 a §5.10).
- [X] Todo endpoint com corpo tem exemplo literal de request e de response — Origem: Prompt 03 — Evidência: `PATCH /webhooks/:id` agora traz o JSON de resposta (§5.4).
- [X] Matriz de erros usa códigos com prefixo `WEBHOOK_` — Origem: Enunciado; Prompt 03 — Evidência: 6 códigos, agora com IDs `FDD-ERR-01` a `05` e `08`.
- [X] Seção "Integração com o sistema existente" nomeia pelo menos 4 caminhos reais — Origem: Enunciado; Prompt 03 — Evidência: 13 arquivos existentes (V11).
- [X] "Observabilidade" cita métricas, logs e tracing — Origem: Enunciado — Evidência: §9. Observação: as "métricas" são indicadores calculáveis por SQL, sem nomes nem instrumento; aceitável porque o projeto só tem Pino e o texto declara isso.
- [X] Tudo que não vem da reunião está marcado `[PROPOSTA]` — Origem: Prompt 03 — Evidência: 41 marcações; a nova decisão sobre `WEBHOOK_INVALID_URL` e a mitigação do bloqueio entre clientes também estão marcadas.
- [X] Arquivos novos rotulados como "novo" — Origem: Prompt 03 — Evidência: os 4 caminhos inexistentes citados são novos e rotulados (V11).
- [X] Prefixo `/api/v1` registrado como proposta — Origem: Prompt 03 — Evidência: §5.1.
- [X] Itens descartados ou adiados ficam em exclusões — Origem: Prompt 03 — Evidência: §3.
- [X] Afirmações sobre o código conferem com o código real — Origem: Prompt 03 e Enunciado, consistência geral — Evidência: 20 de 20 (V12). A frase "primeiro uso de `requireRole`" foi trocada por "já é usado em `src/modules/users/user.routes.ts`", o que `grep` confirma (corrige F-02).
- [X] Códigos de erro e mecanismo de validação coerentes — Origem: Prompt 03 e auditoria (e) — Evidência: §5.1 define que o Zod valida o formato e o `WebhookService` aplica a regra HTTPS lançando `WEBHOOK_INVALID_URL`; §5.2, §5.4, §7 e o critério técnico nº 7 concordam; a alternativa (`VALIDATION_ERROR`) está descrita (corrige F-04). A decisão final continua dependendo dos revisores.
- [X] Compatibilidade da API descrita de forma fiel — Origem: auditoria (e) — Evidência: §10 passa a dizer que `PATCH /orders/:id/status` ganha "um novo modo de falha" quando a inserção na outbox falha, inclusive `422 WEBHOOK_PAYLOAD_TOO_LARGE`.
- [X] Riscos do desenho cobrem o objetivo de latência — Origem: Prompt 03 e PRD-OBJ-01 — Evidência: `FDD-RISK-10` (bloqueio entre clientes) com duas opções de mitigação marcadas `[PROPOSTA]`, e nota na §4.2 (corrige F-05).
- [X] Não repete a argumentação dos ADRs — Origem: Prompt 03 — Evidência: §4.3 perdeu a conta de 14h36m e 2h36m e remete ao ADR-003 e ao Q11.
- [X] Nenhuma alteração fora de `docs/` no commit da etapa — Origem: Prompt 03 — Evidência: `git show --name-status cc0ddeb`.

### 2.5 ADRs (`docs/adrs/ADR-NNN-*.md`)

- [X] Pasta tem entre 5 e 8 ADRs no formato correto — Origem: Enunciado — Evidência: 7 (V2).
- [X] Cada ADR tem Status, Contexto, Decisão, Alternativas Consideradas e Consequências (positivas e negativas) — Origem: Enunciado; Prompt 01 — Evidência: 7/7 com as 8 marcas (V2).
- [X] O conjunto cobre pelo menos 5 das 6 decisões principais — Origem: Enunciado — Evidência: as 6 (outbox, retry e DLQ, HMAC, at-least-once, worker separado, reuso), mais o ADR-007.
- [X] Pelo menos 1 ADR referencia arquivos ou módulos do código — Origem: Enunciado; Prompt 01 — Evidência: 6 ADRs citam `src/` (V2).
- [X] Cada ADR traz pelo menos 1 alternativa e consequências com trade-off explícito — Origem: Enunciado — Evidência: 4, 3, 5, 4, 2, 2 e 1 alternativas.
- [X] Timestamps citados existem, com o falante correto — Origem: Prompt 01 — Evidência: V7.
- [X] Nenhum item descartado ou adiado aparece como decisão — Origem: Prompt 01 — Evidência: auditoria (b).
- [X] HTTPS e 64 KB tratados como requisitos, não ADRs — Origem: Prompt 01 — Evidência: ADR-004 e ADR-007.
- [X] Lacunas marcadas como "não definido na reunião" — Origem: Prompt 01 — Evidência: ADR-002, 003 e 004.
- [X] `docs/adrs/README.md` tem índice e convenção de nomes — Origem: Prompt 01 — Evidência: 7 ADRs com links que resolvem; ADR-003 aparece como "Aceito (contagem de tentativas a confirmar)".
- [X] Um ADR = uma decisão, sem repetir outro ADR — Origem: Prompt 01 — Evidência: o ADR-006 remete ao ADR-002 para entry-point, `PrismaClient` e nome do processador; `src/worker.ts` aparece só no ADR-002 (grep: 0 no ADR-006).
- [X] ADR "Aceito" não depende de interpretação pendente sem sinalizar — Origem: auditoria (c) — Evidência: `ADR-003:3` "Aceito, com a contagem de tentativas sujeita a confirmação (ver Decisão e Q11 do RFC)" (corrige F-03).
- [X] Nenhuma alteração fora de `docs/` no commit da etapa — Origem: Prompt 01 — Evidência: `git show --name-status ade9169`.

### 2.6 Tracker (`docs/TRACKER.md`)

- [X] Arquivo existe e segue o formato de tabela obrigatório — Origem: Enunciado req. 5; Prompt 05 — Evidência: cabeçalho exato; 288 linhas, todas com 6 células (V13).
- [X] IDs únicos e nenhum `|` dentro de célula — Origem: Prompt 05 — Evidência: 0 duplicados; 0 linhas anômalas (V13).
- [X] Pelo menos 70% das linhas têm Fonte `TRANSCRICAO` com `[hh:mm] Nome` válido — Origem: Enunciado — Evidência: 250 de 288 (86,8%), todas válidas (V13).
- [X] Todo par `[hh:mm] Nome` existe na transcrição com o falante correto — Origem: Prompt 05 — Evidência: 0 inválidos em 250 (V13).
- [X] Pelo menos 5 linhas com Fonte `CODIGO` e caminho real — Origem: Enunciado — Evidência: 38 linhas, 17 caminhos distintos, todos existentes (V13).
- [X] Coluna "Documento" aponta para arquivos existentes — Origem: Prompt 05 — Evidência: 0 ausentes (V13).
- [X] Pelo menos 80% dos itens identificáveis dos documentos têm linha correspondente — Origem: Enunciado ("Cobertura mínima"); Prompt 05 — Evidência: 100% das 171 unidades enumeráveis de PRD, RFC e FDD (era 64,7%) e 50 de 78 unidades dos ADRs; total 221 de 249, ou 88,8% (V14). Todos os 46 IDs definidos no PRD têm linha (V15) (corrige F-01).
- [X] Itens `[PROPOSTA]` registrados com Tipo "Proposta" — Origem: Prompt 05 (procedimento 3) — Evidência: 30 linhas "Proposta" (eram 9); as 5 linhas que estavam com outro tipo foram reclassificadas; `FDD-PROP-01` a `10` cobrem as propostas temáticas do FDD (41 marcações, várias no mesmo tema). Itens menores, como `customerId` em query string no `GET`, seguem só no texto do FDD.
- [X] Fonte e Localização de cada linha sustentam o item — Origem: Enunciado — Evidência: as 3 linhas apontadas antes foram corrigidas (RFC-META-01 passou a "Proposta" com [09:50] Larissa; ADR-007-CTX virou "Contexto"; ADR-006-NEG foi dividida em duas); amostra de 20 linhas novas conferida contra a fala citada, sem divergência.
- [X] Todos os IDs de FR, NFR, OBJ, OOS e RISK do PRD têm linha — Origem: Prompt 05 — Evidência: 46 de 46 (V15).
- [ ] Tracker navegável a partir dos documentos — Origem: Prompt 05 ("reuse os IDs que já existem nos documentos") — VIOLADO (parcial) — Severidade: MENOR — Justificativa: 90 de 231 IDs de linhas não-ADR aparecem no documento de origem: PRD 46 de 81, RFC 26 de 40, FDD 18 de 110 (V15). Foram numerados no documento os OOS e riscos do PRD, as alternativas, questões e riscos do RFC, e a matriz de erros e os riscos do FDD. Faltam, por exemplo, `PRD-DEP/CEN/TRD/ACE`, `RFC-META/CTX/PROP`, `FDD-FLX/WRK/CONTRATO/RES/ACE/OBJ/INT` e todos os IDs de ADR — Correção sugerida: acrescentar uma coluna ID às tabelas e listas restantes (F-N1).
- [ ] Granularidade do Tracker nos ADRs — Origem: Prompt 05 (procedimento 1: "liste os itens identificáveis: alternativas, trade-offs") — VIOLADO (parcial) — Severidade: MENOR — Justificativa: dos itens dos 7 ADRs, o Tracker cobre 33 de 34 decisões, 12 de 21 alternativas e 5 de 23 consequências negativas (V14). Faltam, por exemplo, as alternativas "Secret sem rotação", "Rotação com corte imediato" e "Sem assinatura" (ADR-004), as 2 do ADR-006, e a maioria das consequências negativas. O total passa dos 80% exigidos, mas o detalhe dos ADRs fica abaixo — Correção sugerida: acrescentar cerca de 25 linhas de ADR (F-N2).

### 2.7 README do processo (`README.md`) e prompts

- [X] Contém as 6 seções obrigatórias — Origem: Enunciado req. 6; Prompt 06 — Evidência: `README.md:5, 11, 19, 39, 127, 140` (V16).
- [X] Lista pelo menos 1 ferramenta de IA — Origem: Enunciado; Prompt 06 — Evidência: 3 ferramentas.
- [X] Mostra pelo menos 2 prompts em blocos de código, iguais aos de `docs/prompts/` — Origem: Enunciado; Prompt 06 — Evidência: prompts 01 e 05 idênticos (V16). A edição feita no prompt 05 foi fora do bloco de código.
- [X] Descreve pelo menos 2 iterações concretas, e quantas houve — Origem: Enunciado; Prompt 06 — Evidência: 6 iterações; "uma geração por documento, uma rodada de alinhamento… e uma rodada de revisão final com correção e nova auditoria" (`README.md:129`). As nº 1, nº 2 e nº 6 são confirmáveis pelo git (`2bf44e7`, README upstream, `544b841`).
- [X] Afirma corretamente que o código não foi alterado e a transcrição está intacta — Origem: Prompt 06 — Evidência: 2.1.
- [X] É honesto sobre o que ficou como proposta ou em aberto — Origem: Prompt 06 — Evidência: parágrafo final do README.
- [X] Todo caminho citado existe e o README reflete o estado atual — Origem: Prompt 06 — Evidência: V11 não aponta mais `docs/adrs/ADR-001` como caminho; o README diz "Os sete prompts", inclui o passo 8 (revisão) e `docs/REVISAO.md` na navegação.
- [X] Nenhuma alteração além do `README.md` e do prompt 06 no commit da etapa 6 — Origem: Prompt 06 — Evidência: `git show --name-status 35d2815`.
- [ ] Prompts com o resultado da própria verificação registrado — Origem: README ("Critérios de verificação no próprio arquivo de prompt") e Prompts 01 a 07 — AUSENTE (parcial) — Severidade: MENOR — Justificativa: só o prompt 05 tem itens marcados (`[x]`). Os critérios dos prompts 01 a 04 e 06 estão todos `[ ]`, e os do 07 também, embora as etapas tenham sido executadas e esta auditoria as verifique — Correção sugerida: marcar os critérios dos prompts 01 a 04, 06 e 07 com base nesta auditoria (F-N3).

### 2.8 Consistência geral (Enunciado)

- [X] Nenhum requisito, decisão ou restrição registrada nos documentos contradiz a transcrição ou o código — Origem: Enunciado — Evidência: as 232 referências por falante e as 18 afirmações novas batem com a transcrição; 20 de 20 afirmações de código batem (V12). A ambiguidade entre "5 tentativas" e "total 5 tentativas" é da própria reunião e está registrada no RFC (Q11), não como contradição dos documentos.
- [X] Nenhum arquivo de código mencionado nos documentos é inexistente no repositório — Origem: Enunciado — Evidência: os 4 caminhos inexistentes (`src/worker.ts`, `src/modules/webhooks`, `webhook.processor.ts`, `webhook.publisher.ts`) são novos e rotulados (V11).

---

## 3. Auditorias transversais (a a l)

- [X] **(a) Fabricação** — Evidência: 18 afirmações novas ou alteradas conferidas, todas com fala, falante e sentido corretos: "total 5 tentativas" [09:48 Larissa]; timeout de 10 s [09:42 Diego]; revisores Bruno e Diego [09:50 Larissa]; secret compartilhada [09:20 Sofia]; secret devolvida na criação [09:31 Marcos]; revisão de segurança [09:46 Sofia]; 30 dias [09:08 Diego]; portal [09:26 Marcos]; ordenação global [09:14 Marcos]; `publishWebhookEvent` [09:41 Bruno]; "travar" [09:04 Bruno]; limitação conhecida [09:13 Larissa]; `WEBHOOK_INVALID_URL` [09:28 Bruno]; schema Zod [09:23 Sofia]; `event_id` [09:25 Diego]; "quase 15 horas" [09:17 Diego]; vazamento em log [09:22 Diego]; menos de 10 s [09:02 Marcos]. As 32 afirmações da 1ª auditoria continuam válidas nos trechos que não mudaram.
- [X] **(b) Descartado ou adiado** — Evidência: busca por e-mail, rate limiting, dashboard, arquivamento, exactly-once, inbound e multi-worker (V10): só em fora de escopo, alternativa rejeitada, limitação, risco com mitigação "observar" ou questão em aberto.
- [X] **(c) Decisão versus proposta** — Evidência: a contagem de tentativas está rotulada como leitura a confirmar no PRD (FR-09 e §8), no RFC (TL;DR, §4 e Q11), no FDD (§4.3, `[PROPOSTA]`) e no ADR-003 (Status). As novas decisões do FDD estão marcadas `[PROPOSTA]`.
- [X] **(d) Altura dos documentos e duplicação** — Evidência: o RFC não invade o FDD; o PRD não cita mais classes, caminhos ou identificadores técnicos (exceto a rota `GET /orders`, fato do problema). A lista 1m/5m/30m/2h/12h agora aparece em 1 nível por documento: PRD-FR-09 (produto), ADR-003 (decisão), FDD §4.3 (especificação), RFC-Q-11 (questão); README e Tracker são metadocumentos. O RFC deixou de repeti-la em §4.
- [X] **(e) Consistência numérica e terminológica** — Evidência: retry, 2 s, 10 s, 64 KB, 24 h, 100 entregas, estados da outbox e nomes de tabela coincidem (V9). As divergências de comportamento da 1ª auditoria (Zod versus `WEBHOOK_INVALID_URL`; compatibilidade de `PATCH /orders/:id/status`) foram resolvidas.
- [X] **(f) Código** — Evidência: 20 afirmações de código conferidas (V12), todas corretas, incluindo a nova sobre `user.routes.ts` (`requireRole('ADMIN')` na linha 15 e `GET /users/:id`).
- [X] **(g) Tracker** — Evidência: cobertura 88,8%; 86,8% `TRANSCRICAO`; 38 linhas `CODIGO`; 0 pares ou caminhos inválidos; 0 IDs repetidos; propostas tipadas. Os pontos que restam estão em 2.6 (F-N1 e F-N2).
- [X] **(h) Links** — Evidência: 64 links relativos, nenhum quebrado (V6).
- [X] **(i) Escopo da entrega** — Evidência: V3.
- [X] **(j) Honestidade do README** — Evidência: prompts exibidos idênticos aos arquivos; iterações nº 1, nº 2 e nº 6 confirmadas pelo git; a conferência do Tracker "por script" é confirmada por V13. As demais afirmações de processo (subagente Explore, modo de planejamento, plano rejeitado, erro de referência do FDD corrigido antes do commit) não deixam rastro no git; ver seção 8.
- [X] **(k) Mapa de lacunas** — Evidência: as decisões fechadas e os requisitos da transcrição seguem todos no pacote; o risco de bloqueio entre clientes, que faltava, foi acrescentado.
- [X] **(l) Regressões das correções** — Evidência: as correções não introduziram links quebrados (V6), IDs duplicados ou pares inválidos no Tracker (V13), divergência de número (V9) nem diferença entre os prompts do README e os arquivos (V16). Os IDs novos nas tabelas do PRD, RFC e FDD correspondem às linhas do Tracker (V15).

---

## 4. Comparação com a 1ª auditoria

| Falha anterior | Severidade | Situação | Evidência |
| --- | --- | --- | --- |
| F-01 Cobertura do Tracker abaixo de 80% | CRÍTICA | Corrigida | 64,7% para 100% das unidades de PRD, RFC e FDD; 88,8% no total |
| F-02 "Primeiro uso de `requireRole`" | CRÍTICA | Corrigida | FDD §13 agora cita `user.routes.ts`; `grep` confirma o uso existente |
| F-03 "5 tentativas" como fato | MAIOR | Corrigida | Q11 no RFC; rótulo no PRD; Status do ADR-003. Aguarda confirmação humana |
| F-04 `WEBHOOK_INVALID_URL` versus Zod | MAIOR | Corrigida | FDD §5.1, §5.2, §5.4, §7 coerentes, alternativa descrita. Aguarda decisão humana |
| F-05 Bloqueio entre clientes sem risco | MAIOR | Corrigida | `FDD-RISK-10`, `RFC-RISK-09`, `PRD-RISK-08`. Mitigação aguarda decisão humana |
| Data do RFC | MENOR | Corrigida | `RFC.md:9` |
| PRD-OBJ-04 sem rótulo "derivada" | MENOR | Corrigida | `PRD.md` §4 |
| Vazamento técnico no PRD | MENOR | Corrigida | `tests/`, `customer_id` e `order.status_changed` removidos |
| RFC §4 repetindo o ADR-003 | MENOR | Corrigida | RFC §4 |
| PATCH sem response literal | MENOR | Corrigida | FDD §5.4 |
| Compatibilidade de `PATCH /orders/:id/status` | MENOR | Corrigida | FDD §10 |
| FDD §4.3 repetindo o ADR-003 | MENOR | Corrigida | FDD §4.3 |
| ADR-006 × ADR-002 | MENOR | Corrigida | ADR-006 remete ao ADR-002 |
| Propostas sem tipo "Proposta" | MENOR | Corrigida | 30 linhas "Proposta"; 5 reclassificadas |
| Fontes e tipos do Tracker | MENOR | Corrigida | 3 linhas ajustadas |
| IDs do Tracker fora dos documentos | MENOR | Parcial | 31/155 para 90/231 (F-N1) |
| README desatualizado | MENOR | Corrigida | README cita 7 prompts, passo 8 e `docs/REVISAO.md` |

---

## 5. Pendências de decisão e inconsistências

Não há inconsistência entre documentos sem tratamento. As pendências abaixo estão declaradas como proposta ou questão em aberto e dependem de pessoas:

| Item | Onde está registrado | Quem decide | Efeito se a leitura mudar |
| --- | --- | --- | --- |
| Contagem de "5 tentativas" (6 envios ou 5) | RFC Q11; ADR-003 (Status e Decisão); PRD-FR-09; FDD §4.3 | Larissa e Diego | ADR-003, PRD-FR-09, FDD §4.3 e a lista de intervalos mudam |
| Onde nasce `WEBHOOK_INVALID_URL` | FDD §5.1 (proposta e alternativa) | Revisores (Larissa, Bruno, Diego) | Com a alternativa, o código sai da matriz de erros e o critério nº 7 muda |
| Mitigação do bloqueio entre clientes | FDD-RISK-10; RFC-RISK-09; PRD-RISK-08 | Revisores | A opção de concorrência interna tensiona o worker único do ADR-002 |
| Prazo: "fim do trimestre" [09:00] e "fim de novembro" [09:45] | PRD §2 cita as duas datas | Marcos | A reunião não as reconcilia; o PRD também não (observação, não falha) |

---

## 6. Verificações automatizadas

Scripts em `/tmp/claude-1000/s/762718421022/scratchpad/` (`tracker_check.py`, `coverage.py`, `links_paths.py`); demais comandos na raiz do repositório, sobre o commit `96367d7`.

| # | Verificação | Comando | Resultado |
| --- | --- | --- | --- |
| V1 | Arquivos do pacote | `git ls-files docs README.md` | PRD, RFC, FDD, TRACKER, 7 ADRs, índice e 7 prompts |
| V2 | Nomes e seções dos ADRs | `ls docs/adrs \| grep -cE '^ADR-[0-9]{3}-…'` e `grep` de 8 marcas por arquivo | 7 arquivos; 0 marcas ausentes; 6 ADRs citam `src/` |
| V3 | Escopo do diff | `git diff --name-only e7f6311..HEAD \| grep -v '^docs/'` | só `README.md`; `TRANSCRICAO.md`, `src`, `prisma`, `tests` e `package.json` sem diferença |
| V4 | Seções | `grep -c '^## '` | PRD 12; RFC 8; FDD 13 (12 obrigatórias + modelo de dados) |
| V5 | Requisitos do PRD | `grep -oE '^\| PRD-FR-[0-9]+'` | 15 FR, 12 NFR |
| V6 | Links relativos | `links_paths.py` | 64 verificados, 0 quebrados |
| V7 | Timestamps e falantes | script Python (`09:\d\d` e `hh:mm Nome`) em PRD, RFC, FDD e ADRs | 355 timestamps, 0 inexistentes; 232 pares, 0 falantes errados |
| V8 | Tamanho | `wc -w` | RFC 1.783; PRD 2.838; FDD 4.340 palavras |
| V9 | Consistência numérica | `grep -c` de 64 KB, 24 h, 12h, 100, 10 s e 2 s por documento; leitura cruzada | valores coincidentes |
| V10 | Descartados e altura | `grep -i -E "e-mail\|rate limit\|dashboard\|arquiv\|exactly\|inbound\|multi"`; busca de identificadores e caminhos no PRD e de DDL e `WEBHOOK_` no RFC | só em contexto de exclusão; PRD sem classes ou caminhos; RFC sem DDL ou matriz |
| V11 | Caminhos citados | `links_paths.py` | 4 inexistentes, todos novos e rotulados |
| V12 | Fatos de código | leitura de `order.service.ts`, `http-errors.ts`, `auth.middleware.ts`, `error.middleware.ts`, `logger`, `routes`, `server.ts`, `package.json`, `schema.prisma`; `grep -rn "requireRole(" src` | 20 de 20 corretas; `requireRole('ADMIN')` em `user.routes.ts:15` |
| V13 | Estrutura do Tracker | `tracker_check.py` | 288 linhas; 0 duplicados; 0 fora de 6 células; 250 `TRANSCRICAO` (86,8%); 38 `CODIGO`; 0 pares e 0 caminhos inválidos |
| V14 | Cobertura do Tracker | `coverage.py` e contagem das seções de ADR | 171 de 171 unidades de PRD, RFC e FDD; 50 de 78 de ADR; total 221 de 249 (88,8%) |
| V15 | IDs no documento de origem | script Python | 90 de 231 (PRD 46/81, RFC 26/40, FDD 18/110); 46 de 46 IDs do PRD com linha no Tracker |
| V16 | README | `grep '^## '` e comparação dos blocos ```text com `docs/prompts/` | 6 seções; prompts 01 e 05 idênticos; "Os sete prompts" |
| V17 | Histórico | `git log --oneline`; `git show --stat 2bf44e7` | etapas 1 a 7 e correções em commits distintos; iterações nº 1, 2 e 6 confirmadas |

---

## 7. Plano de correção

| Prioridade | Falha | Arquivo | Ação | Esforço (estimativa do revisor) |
| --- | --- | --- | --- | --- |
| MENOR | F-N1 | `docs/PRD.md`, `RFC.md`, `FDD.md`, ADRs | Acrescentar coluna ID às tabelas e listas restantes para que os IDs do Tracker apareçam nos documentos | M |
| MENOR | F-N2 | `docs/TRACKER.md` | Acrescentar cerca de 25 linhas para alternativas e consequências negativas dos ADRs | P |
| MENOR | F-N3 | `docs/prompts/01`–`04`, `06`, `07` | Marcar `[x]` nos critérios de verificação com base nesta auditoria | P |
| Decisão | Q11, `WEBHOOK_INVALID_URL`, FDD-RISK-10 | RFC e ADRs | Levar à sessão de revisão de Larissa, Bruno e Diego e registrar as respostas | fora do escopo de texto |

---

## 8. Limites desta revisão

- **Não verificável pelo repositório:** o README afirma o uso de um subagente Explore, do modo de planejamento, de um plano inicial rejeitado e de uma correção de referência cruzada no FDD antes do commit. Nada disso deixa rastro no git. Não encontrei contradição, mas não confirmei.
- **Mesmo autor:** a auditoria e as correções foram feitas na mesma sessão e pelo mesmo agente que gerou o pacote. As verificações por script reduzem o viés, mas a leitura crítica de F-05 e da "altura" dos documentos continua dependendo de julgamento. Uma revisão humana externa seguiria sendo útil.
- **Cobertura do Tracker:** "item identificável" não tem definição objetiva no enunciado. Usei unidades enumeráveis (linhas de tabela, listas numeradas e bullets dos ADRs). Os 100% de PRD, RFC e FDD resultam de linhas escritas para mapear essas unidades uma a uma; outra enumeração, mais fina, poderia baixar o número. Fluxos e contratos do FDD (cerca de 30 itens) não entraram na contagem; todos têm linha.
- **Semântica do Tracker:** pares timestamp e falante foram conferidos por script nas 250 linhas; a adequação do sentido foi conferida por amostra (cerca de 50 linhas somando as duas auditorias), não em todas.
- **Tamanho do RFC em páginas:** estimado por palavras (cerca de 500 por página).
- **Não executei** os testes da aplicação nem avaliei a viabilidade de compilação do que o FDD propõe; a revisão é documental.
- **Esta revisão não alterou nenhum documento do pacote.** O único arquivo escrito é `docs/REVISAO.md`.
