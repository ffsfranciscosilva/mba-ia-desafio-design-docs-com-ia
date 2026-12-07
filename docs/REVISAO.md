# Relatório Técnico de Revisão do Pacote de Design Docs

- **Data:** 2026-12-07
- **Commit auditado:** `e0376b6` (branch `develop`, árvore limpa antes da geração deste relatório)
- **Escopo:** `README.md`, `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md`, `docs/TRACKER.md`, `docs/adrs/` (7 ADRs + índice) e `docs/prompts/01` a `06`. Fontes de verdade: `TRANSCRICAO.md` e o código em `src/`, `prisma/`, `tests/`.
- **Método:** leitura integral de todos os documentos, da transcrição e do enunciado original (recuperado de `git show 35d2815^:README.md`); contagens e conferências por script (seção 6); conferência de 32 afirmações contra a transcrição e de 20 contra o código. Critérios em três camadas: enunciado original, prompts 01 a 06 e consistência cruzada. Em conflito, vale o enunciado.
- **Convenção:** `[X]` cumprido, com evidência. `[ ]` violado ou ausente, com justificativa. Cumprimento parcial conta como `[ ]`. Severidade: CRÍTICA (reprova critério obrigatório ou fabrica fato), MAIOR (contradição, duplicação relevante ou item sem origem), MENOR (forma e polimento).

---

## 1. Veredito executivo

**VEREDITO: REPROVADO nesta versão**, por 2 falhas CRÍTICAS que atingem critérios de aceite obrigatórios do enunciado. Nada indica retrabalho estrutural: as duas falhas e as 3 MAIORES se corrigem editando texto, sem mudar a arquitetura documentada.

**Placar geral:** **78 de 102 itens cumpridos (76,5%); 24 itens violados ou ausentes.**

| Bloco | Cumpridos / total |
| --- | --- |
| 2.1 Estrutura e escopo | 6 / 6 |
| 2.2 PRD | 12 / 15 |
| 2.3 RFC | 13 / 16 |
| 2.4 FDD | 13 / 19 |
| 2.5 ADRs | 11 / 13 |
| 2.6 Tracker | 7 / 11 |
| 2.7 README | 8 / 9 |
| 2.8 Consistência geral | 1 / 2 |
| 3. Auditorias transversais (a a k) | 7 / 11 |

**Falhas por severidade:** CRÍTICA 2 · MAIOR 3 · MENOR 12.

**As falhas mais importantes**

1. **[CRÍTICA] Cobertura do Tracker abaixo de 80% (F-01).** O critério obrigatório pede 80% dos itens identificáveis. Contando as unidades enumeráveis dos documentos, a cobertura medida fica entre 65% e 77%. O próprio prompt 05 deixa esse critério sem marcar.
2. **[CRÍTICA] FDD afirma algo falso sobre o código (F-02).** O FDD §13 diz que o replay é "o primeiro uso de `requireRole` em rota". `requireRole('ADMIN')` já é usado em `src/modules/users/user.routes.ts:15`. Viola "nenhuma decisão ou restrição contradiz o código".
3. **[MAIOR] Interpretação de "5 tentativas" tratada como decisão (F-03).** PRD e RFC afirmam "5 reenvios após o envio inicial" como fato. A reunião diz "total 5 tentativas" em [09:48]. O ADR-003 e o FDD reconhecem que é interpretação a confirmar, mas o RFC (o documento submetido à revisão) não a lista em "Questões em aberto".
4. **[MAIOR] `WEBHOOK_INVALID_URL` contradiz a validação via Zod descrita no mesmo FDD (F-04).** O error middleware transforma qualquer `ZodError` em `VALIDATION_ERROR`. O critério técnico nº 7 não é testável como escrito.
5. **[MAIOR] Risco de bloqueio entre clientes não identificado (F-05).** O worker é sequencial, com timeout de 10 s por chamada. Um cliente lento atrasa os demais acima da meta de 10 s. Nenhum documento registra isso. É julgamento do revisor, não violação literal do enunciado.

**Pontos fortes verificados (para equilíbrio):** 346 timestamps citados existem na transcrição; 223 pares "hh:mm Nome" têm o falante correto; 59 links relativos resolvem; nenhum arquivo fora de `docs/` e `README.md` foi alterado; nenhum item descartado ou adiado virou requisito; as lacunas da reunião estão rotuladas como `[PROPOSTA]` (38 ocorrências no FDD).

---

## 2. Checklists por documento

### 2.1 Estrutura do entregável e escopo (Enunciado: "Estrutura obrigatória" e regra de não alterar código)

- [X] `README.md` substituído pelo processo de produção — Origem: Enunciado req. 6 — Evidência: `README.md:1` "Design Docs com IA: Sistema de Webhooks…"; enunciado preservado no git.
- [X] `TRANSCRICAO.md` não alterada — Origem: Enunciado — Evidência: `git diff 7ef4317..HEAD -- TRANSCRICAO.md` vazio.
- [X] `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md`, `docs/TRACKER.md` existem — Origem: Enunciado — Evidência: V1.
- [X] `docs/adrs/` tem de 5 a 8 arquivos `ADR-NNN-titulo-em-kebab-case.md` — Origem: Enunciado req. 4 — Evidência: 7 arquivos, todos no padrão (V2).
- [X] Nenhuma alteração em `src/`, `prisma/`, `tests/` ou configuração — Origem: Enunciado e prompts 01 a 06 — Evidência: `git diff --name-status e7f6311..HEAD` lista só `README.md` e arquivos em `docs/` (V3). A remoção de `fase-2/` aparece só no diff contra `init` e vem do commit upstream `f4354f9`, não deste trabalho.
- [X] Todos os documentos em Markdown — Origem: Enunciado — Evidência: extensão `.md`.

### 2.2 PRD (`docs/PRD.md`)

- [X] Arquivo existe e está em Markdown — Origem: Enunciado — Evidência: V1.
- [X] Contém as 12 seções obrigatórias, na ordem — Origem: Enunciado req. 1; Prompt 04 — Evidência: V4 (seções 1 a 12).
- [X] Pelo menos 8 requisitos funcionais discutidos na reunião, com ID `PRD-FR-NN` e timestamp — Origem: Enunciado; Prompt 04 — Evidência: 15 FR, todos com `[hh:mm]` (V5).
- [X] Pelo menos 1 objetivo com métrica e meta quantitativa — Origem: Enunciado; Prompt 04 — Evidência: PRD-OBJ-01, "menos de 10 segundos", `[09:02 Marcos]` (`PRD.md:39`).
- [X] "Fora de escopo" lista pelo menos 2 itens descartados ou adiados — Origem: Enunciado; Prompt 04 — Evidência: 7 itens com origem (`PRD.md:60-68`).
- [X] "Riscos" tem pelo menos 2 riscos com probabilidade, impacto e mitigação — Origem: Enunciado; Prompt 04 — Evidência: 7 riscos com as 3 colunas (`PRD.md:132-140`).
- [X] Probabilidade e impacto rotulados como avaliação do autor, não decisão da reunião — Origem: Prompt 04 — Evidência: `PRD.md:130`.
- [X] Requisitos não funcionais com ID `PRD-NFR-NN` — Origem: Prompt 04 — Evidência: 12 NFR (V5).
- [X] Decisões e trade-offs em linguagem de produto, com link para o ADR — Origem: Prompt 04 — Evidência: `PRD.md:109-116` (6 linhas, 7 links).
- [X] Itens descartados ou adiados aparecem só em "fora de escopo", riscos ou ponto em aberto — Origem: Prompt 04 — Evidência: auditoria (b), seção 3.
- [ ] Metas quantitativas derivadas rotuladas como derivadas — Origem: Prompt 04 — VIOLADO — Severidade: MENOR — Justificativa: PRD-OBJ-02 está rotulada como "Derivada", mas PRD-OBJ-04 ("Zero" mudanças de status sem notificação, `PRD.md:42`) é uma meta numérica derivada de uma frase qualitativa de [09:40] Bruno ("Não pode ter caso de status mudar e evento não sair") e não recebe o rótulo — Correção sugerida: marcar PRD-OBJ-04 como "Derivada de [09:40 Bruno]".
- [ ] Sem detalhe de implementação (nomes de classe, caminhos de arquivo, fluxo interno) — Origem: Prompt 04 — VIOLADO — Severidade: MENOR — Justificativa: `PRD.md:161` cita o caminho `tests/`; há identificadores técnicos em `customer_id` (`PRD.md:88`) e `order.status_changed` (PRD-FR-06). O resto do PRD respeita a altura — Correção sugerida: trocar por "o diretório de testes do projeto" e usar "identificador do cliente" no texto de produto.
- [ ] Nenhuma interpretação apresentada como decisão fechada — Origem: Prompt 04 (regra "nada de requisito sem origem") e auditoria (c) — VIOLADO — Severidade: MAIOR — Justificativa: PRD-FR-09 (`PRD.md:82`), o cenário 3, a linha de §8 ("Cinco reenvios") e o critério 5 afirmam "5 reenvios após o envio inicial" sem marcar como interpretação. A reunião diz "total 5 tentativas" em [09:48]. Ver F-03 — Correção sugerida: acrescentar "(leitura a confirmar, ver ADR-003)" ao PRD-FR-09 e à linha de §8.
- [X] Não contradiz RFC, FDD nem ADRs nos números e nomes — Origem: Prompt 04 — Evidência: V9; intervalos, 10 s, 64 KB, 24 h e 100 entregas idênticos nos documentos.
- [X] Nenhuma alteração fora de `docs/` neste commit — Origem: Prompt 04 — Evidência: `git show --name-status 17debcc`.

### 2.3 RFC (`docs/RFC.md`)

- [X] Arquivo existe e está em Markdown — Origem: Enunciado — Evidência: V1.
- [X] Contém as 8 seções obrigatórias — Origem: Enunciado req. 2; Prompt 02 — Evidência: V4 (seções 1 a 8).
- [X] Revisores são os participantes da reunião — Origem: Enunciado — Evidência: `RFC.md:10` lista os 5.
- [ ] Metadados completos (autor, status, data, revisores) — Origem: Enunciado req. 2; Prompt 02 — AUSENTE (data) — Severidade: MENOR — Justificativa: o campo "Data" traz "Não informada na transcrição" (`RFC.md:9`). A reunião não informa o dia, mas o RFC é um documento novo e deveria carregar a data da submissão — Correção sugerida: preencher com a data de submissão do RFC.
- [X] "Alternativas consideradas" lista pelo menos 2 alternativas descartadas, cada uma com o trade-off — Origem: Enunciado; Prompt 02 — Evidência: 6 alternativas na tabela de `RFC.md:56-63`.
- [X] "Questões em aberto" lista pelo menos 2 pontos levantados na reunião e não decididos ou adiados — Origem: Enunciado; Prompt 02 — Evidência: itens 1 a 6 (`RFC.md:69-74`).
- [X] Lacunas da análise separadas e rotuladas como tal — Origem: Prompt 02 — Evidência: subtítulo "Lacunas identificadas na análise" (`RFC.md:76`), itens 7 a 10.
- [X] Referencia, com link, pelo menos 2 ADRs — Origem: Enunciado; Prompt 02 — Evidência: 7 links, todos resolvem (V6).
- [X] Tem entre 2 e 4 páginas — Origem: Enunciado; Prompt 02 — Evidência: 1.597 palavras (V8), cerca de 3 páginas.
- [X] Inclui diagrama de componentes — Origem: Prompt 02 — Evidência: bloco `mermaid` em `RFC.md:27-38`.
- [X] Sem detalhe que pertença ao FDD (DDL, colunas, payloads completos, matriz de erros, fluxo passo a passo) — Origem: Enunciado; Prompt 02 — Evidência: busca por `CREATE TABLE`, `VARCHAR`, `"event_id"` e `WEBHOOK_*` sem resultado no RFC (V10).
- [X] Itens descartados ou adiados não aparecem como requisito — Origem: Prompt 02 — Evidência: auditoria (b).
- [ ] Decisão dos ADRs resumida em uma linha, sem repetir o conteúdo — Origem: Prompt 02 — VIOLADO — Severidade: MENOR — Justificativa: §4 repete a lista completa dos intervalos de retry e as regras do replay (`RFC.md:45`), que já estão no ADR-003 — Correção sugerida: reduzir a linha de retry a "backoff exponencial com DLQ e replay manual ([ADR-003])".
- [ ] "Questões em aberto" cobre as ambiguidades que dependem dos revisores — Origem: Prompt 02 e auditoria (c) — AUSENTE — Severidade: MAIOR — Justificativa: a leitura de "5 tentativas" (envio inicial + 5 reenvios) é, segundo o ADR-003 (`ADR-003:13`), uma interpretação que os revisores precisam confirmar. O RFC é o documento enviado à revisão, mas não a lista em §6; o TL;DR (`RFC.md:15`) a afirma como fato. Ver F-03 — Correção sugerida: acrescentar a Q11 "Contagem de '5 tentativas'", com as duas leituras e seu impacto.
- [X] Cada afirmação relevante cita timestamp ou arquivo — Origem: Prompt 02 — Evidência: 346 timestamps válidos nos documentos (V7); amostra de §3, §4 e §7 integralmente citada.
- [X] Nenhuma alteração fora de `docs/` neste commit — Origem: Prompt 02 — Evidência: `git show --name-status 494fb34`.

### 2.4 FDD (`docs/FDD.md`)

- [X] Arquivo existe e está em Markdown — Origem: Enunciado — Evidência: V1.
- [X] Contém as 12 seções obrigatórias, incluindo "Integração com o sistema existente" — Origem: Enunciado req. 3; Prompt 03 — Evidência: V4 (seções 1 a 13; "Modelo de dados" é seção extra e a integração é a 13).
- [X] Fluxos detalhados cobrem criação na outbox, worker, retry e DLQ — Origem: Enunciado; Prompt 03 — Evidência: §4.1 a §4.4.
- [X] "Contratos públicos" tem pelo menos 4 endpoints HTTP com payload de exemplo e status codes — Origem: Enunciado; Prompt 03 — Evidência: 7 endpoints (§5.2 a §5.7 e §5.10) com status codes, mais o contrato de saída (§5.8). Ver o item de PATCH abaixo.
- [ ] Todo endpoint com corpo tem exemplo literal de request e de response — Origem: Prompt 03 ("request e response de exemplo") — VIOLADO — Severidade: MENOR — Justificativa: `PATCH /webhooks/:id` (§5.4) traz o request, mas a response é "o webhook atualizado, no formato de 5.3", sem JSON literal — Correção sugerida: acrescentar o JSON de resposta do PATCH.
- [X] Matriz de erros usa códigos com prefixo `WEBHOOK_` — Origem: Enunciado; Prompt 03 — Evidência: 6 códigos na matriz (`FDD.md:310-317`), todos com o prefixo.
- [X] Seção "Integração com o sistema existente" nomeia pelo menos 4 caminhos reais — Origem: Enunciado; Prompt 03 — Evidência: 13 arquivos existentes (V11).
- [X] "Observabilidade" cita métricas, logs e tracing — Origem: Enunciado — Evidência: `FDD.md:340-353` (observação: as "métricas" são indicadores calculáveis por SQL, sem nomes de métrica ou instrumento; aceitável porque o projeto só tem Pino e o texto declara isso).
- [X] Tudo que não vem da reunião está marcado `[PROPOSTA]` — Origem: Prompt 03 — Evidência: 38 ocorrências; amostra de 25 itens (rotas, tabelas, formato de assinatura, critério de sucesso) sem item inventado fora do rótulo.
- [X] Arquivos novos rotulados como "novo" — Origem: Prompt 03 — Evidência: `src/worker.ts (novo)`, `webhook.schemas.ts, novo`, "todos novos" na estrutura do módulo.
- [X] Prefixo `/api/v1` registrado como proposta — Origem: Prompt 03 — Evidência: `FDD.md:112`.
- [X] Itens descartados ou adiados ficam em exclusões — Origem: Prompt 03 — Evidência: `FDD.md:34-41`.
- [X] Não contradiz ADRs nem RFC — Origem: Prompt 03 — Evidência: V9 (ver F-03 para a leitura de retry, sinalizada como tensão no próprio FDD).
- [ ] Afirmações sobre o código conferem com o código real — Origem: Prompt 03 ("código real, lido antes de citar") e Enunciado, consistência geral — VIOLADO — Severidade: CRÍTICA — Justificativa: `FDD.md:406` diz que `requireRole('ADMIN')` no replay "é o primeiro uso de `requireRole` em rota". `src/modules/users/user.routes.ts:15` já usa `requireRole('ADMIN')`. As outras 19 afirmações de código conferidas estão corretas (V12) — Correção sugerida: remover a frase ou trocar por "reutiliza `requireRole`, já usado em `user.routes.ts`".
- [ ] Códigos de erro e mecanismo de validação são coerentes entre si — Origem: Prompt 03 e auditoria (e) — VIOLADO — Severidade: MAIOR — Justificativa: `FDD.md:117` diz que o HTTPS é "validado no schema Zod", e §13 diz que `error.middleware.ts` segue sem alteração. Esse middleware converte todo `ZodError` em `VALIDATION_ERROR` (`src/middlewares/error.middleware.ts:26-33`). Mesmo assim §5.2, §7 e o critério técnico nº 7 exigem `WEBHOOK_INVALID_URL` para URL `http://`. O código só sai se a checagem for feita fora do Zod, e o FDD não diz onde. Ver F-04 — Correção sugerida: definir onde `WEBHOOK_INVALID_URL` é lançado (por exemplo, no service) ou aceitar `VALIDATION_ERROR` e ajustar o critério.
- [ ] Compatibilidade da API descrita de forma fiel — Origem: auditoria (e) — VIOLADO — Severidade: MENOR — Justificativa: `FDD.md:359` diz que `PATCH /orders/:id/status` "mantém request e response". Mas §4.1 passo 6 faz o `changeStatus` poder falhar com `WEBHOOK_PAYLOAD_TOO_LARGE` (422) e a falha de qualquer inserção da outbox também o desfaz. É um novo modo de falha numa rota existente — Correção sugerida: registrar esse novo status de erro em "Dependências e compatibilidade".
- [ ] Riscos do desenho cobrem o objetivo de latência — Origem: Prompt 03 ("Riscos e mitigação") e PRD-OBJ-01, por julgamento do revisor — AUSENTE — Severidade: MAIOR — Justificativa: §4.2 processa o lote "em ordem", um evento por vez, com timeout de 10 s. Um endpoint sem resposta atrasa até 10 s cada evento seguinte, inclusive de outros clientes. Isso desafia a meta de menos de 10 s, e o risco não consta em §12 nem no RFC. Ver F-05 — Correção sugerida: registrar o risco e a mitigação (por exemplo, envio concorrente por webhook ou lote menor).
- [ ] Não repete a argumentação dos ADRs — Origem: Prompt 03 — VIOLADO — Severidade: MENOR — Justificativa: §4.3 reproduz a conta que justifica a leitura de "5 tentativas" (14h36m e 2h36m), que o ADR-003 já traz — Correção sugerida: manter só a tabela e linkar o ADR-003.
- [X] Nenhuma alteração fora de `docs/` neste commit — Origem: Prompt 03 — Evidência: `git show --name-status cc0ddeb`.

### 2.5 ADRs (`docs/adrs/ADR-NNN-*.md`)

- [X] Pasta tem entre 5 e 8 ADRs no formato `ADR-NNN-titulo-em-kebab-case.md` — Origem: Enunciado — Evidência: 7 (V2).
- [X] Cada ADR tem Status, Contexto, Decisão, Alternativas Consideradas e Consequências — Origem: Enunciado; Prompt 01 — Evidência: 7/7 com todas as 8 marcas, incluindo Positivas, Negativas e Referências (V2).
- [X] O conjunto cobre pelo menos 5 das 6 decisões principais — Origem: Enunciado — Evidência: as 6 estão cobertas: outbox (001), retry e DLQ (003), HMAC (004), at-least-once (005), worker separado (002), reuso (006); mais o ADR-007.
- [X] Pelo menos 1 ADR referencia arquivos ou módulos do código — Origem: Enunciado; Prompt 01 — Evidência: ADR-001, 002, 003, 006 e 007 citam caminhos reais (V2).
- [X] Cada ADR traz pelo menos 1 alternativa real e consequências com trade-off explícito — Origem: Enunciado — Evidência: 4, 3, 5, 4, 2, 2 e 1 alternativas; subseções Positivas e Negativas em todos.
- [X] Timestamps citados existem na transcrição, com o falante correto — Origem: Prompt 01 — Evidência: V7 (nenhum timestamp inexistente) e verificação de falantes nas Referências (nenhuma divergência).
- [X] Nenhum item descartado ou adiado aparece como decisão — Origem: Prompt 01 — Evidência: auditoria (b); e-mail, exactly-once e multi-worker só como alternativa rejeitada ou limitação.
- [X] HTTPS e 64 KB tratados como requisitos, não ADRs — Origem: Prompt 01 — Evidência: ADR-004 (`:18`) e ADR-007 (`:14`).
- [X] Lacunas marcadas como "não definido na reunião" — Origem: Prompt 01 — Evidência: ADR-002 (`:36`), ADR-003 (`:37`), ADR-004 (`:36`).
- [X] `docs/adrs/README.md` tem índice e convenção de nomes — Origem: Prompt 01 — Evidência: tabela com 7 ADRs e links que resolvem (V6).
- [ ] Um ADR = uma decisão, sem repetir outro ADR — Origem: Prompt 01 — VIOLADO — Severidade: MENOR — Justificativa: ADR-006 repete decisões já registradas no ADR-002 (entry-point `src/worker.ts`, nome do processador não fechado, `PrismaClient` próprio) — Correção sugerida: no ADR-006, trocar esses itens por um link ao ADR-002.
- [ ] ADR "Aceito" não depende de interpretação pendente — Origem: auditoria (c) — VIOLADO — Severidade: MAIOR (mesmo problema de F-03) — Justificativa: o ADR-003 tem Status "Aceito" e diz, no mesmo texto, que "se os revisores entenderem que são 5 envios no total… este ADR deve ser revisado" (`ADR-003:13`). Para o leitor, a decisão está fechada; para o texto, não está — Correção sugerida: registrar no ADR-003 "Aceito, com a contagem de tentativas sujeita a confirmação" ou resolver a ambiguidade com a Larissa e o Diego.
- [X] Nenhuma alteração fora de `docs/` neste commit — Origem: Prompt 01 — Evidência: `git show --name-status ade9169`.

### 2.6 Tracker (`docs/TRACKER.md`)

- [X] Arquivo existe e segue o formato de tabela obrigatório — Origem: Enunciado req. 5; Prompt 05 — Evidência: cabeçalho exato `| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |` (`TRACKER.md:7`); 211 linhas, todas com 6 células (V13).
- [X] IDs únicos e nenhum `|` dentro de célula — Origem: Prompt 05 — Evidência: 0 IDs duplicados; 0 linhas com contagem anormal de `|` (V13).
- [X] Pelo menos 70% das linhas têm Fonte `TRANSCRICAO` com `[hh:mm] Nome` válido — Origem: Enunciado — Evidência: 178 de 211 (84,4%), todas com formato válido (V13).
- [X] Todo par `[hh:mm] Nome` existe na transcrição com o falante correto — Origem: Prompt 05 — Evidência: 0 pares inválidos em 178 (V13).
- [X] Pelo menos 5 linhas com Fonte `CODIGO` e caminho real — Origem: Enunciado — Evidência: 33 linhas, 16 caminhos distintos, todos existentes (V13).
- [X] Coluna "Documento" aponta para arquivos existentes — Origem: Prompt 05 — Evidência: 0 ausentes (V13).
- [ ] Pelo menos 80% dos itens identificáveis dos documentos têm linha correspondente — Origem: Enunciado ("Cobertura mínima"); Prompt 05 — VIOLADO — Severidade: CRÍTICA — Justificativa: a cobertura medida é de 65% a 77%. Pelas 167 unidades enumeráveis em PRD, RFC e FDD (tabelas e listas numeradas), o Tracker cobre 108, ou 64,7% (V14). Os pontos mais descobertos são: critérios de aceitação do PRD (0 de 10), objetivos técnicos do FDD (0 de 7), riscos do FDD (2 de 11), resiliência (3 de 10), critérios de aceite do FDD (4 de 12), cenários do PRD (2 de 6) e dependências do PRD (3 de 7). Mesmo supondo que todo item dos ADRs e dos fluxos e contratos do FDD esteja coberto, o máximo é 76,7%. O próprio prompt 05 deixa esse critério sem marcar (`05-gerar-tracker.md`, último item). Ver F-01 — Correção sugerida: acrescentar cerca de 45 linhas (estimativa do revisor) para os blocos descobertos.
- [ ] Itens `[PROPOSTA]` registrados com Tipo "Proposta" — Origem: Prompt 05 (procedimento 3) — VIOLADO — Severidade: MENOR — Justificativa: o FDD tem 38 `[PROPOSTA]`; o Tracker tem 9 linhas "Proposta". Há propostas registradas com outro tipo: FDD-CONTRATO-04 (remoção lógica), FDD-CONTRATO-05 (rota de rotação), FDD-ERR-03 e FDD-ERR-05 (códigos propostos), FDD-DLQ-02 (reuso do mesmo `event_id`) — Correção sugerida: reclassificar essas linhas e acrescentar as propostas sem linha.
- [ ] Fonte e Localização de cada linha sustentam o item — Origem: Enunciado ("Se você não consegue preencher a Localização…") — VIOLADO — Severidade: MENOR — Justificativa: RFC-META-01 ("revisores são os participantes") aponta para [09:00] Larissa, mas a regra vem do enunciado, não da fala; ADR-007-CTX tem Tipo "Questão em aberto" para uma dúvida que a própria reunião fechou em [09:52]; ADR-006-NEG usa `CODIGO` (`logger/index.ts`) para um trade-off de acoplamento que é análise — Correção sugerida: corrigir esses três registros.
- [ ] Tracker navegável a partir dos documentos — Origem: Prompt 05 ("reuse os IDs que já existem nos documentos") — VIOLADO — Severidade: MENOR — Justificativa: só 31 dos 155 IDs de linhas não-ADR aparecem no documento de origem (todos no PRD: FR, NFR, OBJ). Nenhum ID de RFC ou FDD aparece no próprio arquivo, e o PRD não numera riscos, fora de escopo, dependências e cenários, apesar de o prompt citar `PRD-OOS-01` e `PRD-RISK-01` como IDs "existentes" (V15) — Correção sugerida: numerar essas linhas nas tabelas do PRD, do RFC e do FDD.
- [X] Todos os IDs de FR, NFR e OBJ do PRD têm linha — Origem: Prompt 05 — Evidência: 31 de 31 (V15).

### 2.7 README do processo (`README.md`)

- [X] Contém as 6 seções obrigatórias — Origem: Enunciado req. 6; Prompt 06 — Evidência: `README.md:5, 11, 19, 38, 126, 138` (V16).
- [X] Lista pelo menos 1 ferramenta de IA — Origem: Enunciado; Prompt 06 — Evidência: 3 ferramentas (`README.md:13-15`).
- [X] Mostra pelo menos 2 prompts em blocos de código, iguais aos de `docs/prompts/` — Origem: Enunciado; Prompt 06 — Evidência: prompts 01 e 05, byte a byte idênticos (V16).
- [X] Descreve pelo menos 2 iterações concretas — Origem: Enunciado; Prompt 06 — Evidência: 5 iterações. As nº 1 e nº 2 foram confirmadas pelo git (commit `2bf44e7` altera ADR-003, RFC, PRD e FDD; o README upstream sugeria `0001-titulo…`, V17).
- [X] Informa quantas iterações principais houve — Origem: Enunciado req. 6 — Evidência: "uma geração por documento, mais uma rodada de alinhamento entre documentos e correções pontuais" (`README.md:128`).
- [X] Afirma corretamente que o código não foi alterado e a transcrição está intacta — Origem: Prompt 06 — Evidência: `README.md:9`, confirmado em 2.1.
- [X] É honesto sobre o que ficou como proposta ou em aberto — Origem: Prompt 06 — Evidência: `README.md:158`.
- [ ] Todo caminho citado existe e o README reflete o estado atual — Origem: Prompt 06 — VIOLADO — Severidade: MENOR — Justificativa: a tabela de `README.md:153` cita `docs/adrs/ADR-001` a `ADR-007`, que não é um caminho real. O README também diz "Os seis prompts" e lista `01` a `06`, mas existe o prompt `07` e esta revisão, que o README não menciona — Correção sugerida: citar os arquivos pelos nomes completos e acrescentar a etapa 7 ao workflow e à navegação.
- [X] Nenhuma alteração além do `README.md` e do prompt 06 no commit da etapa — Origem: Prompt 06 — Evidência: `git show --name-status 35d2815`.

### 2.8 Consistência geral (Enunciado)

- [ ] Nenhum requisito, decisão ou restrição registrada nos documentos contradiz a transcrição ou o código — Origem: Enunciado — VIOLADO — Severidade: CRÍTICA — Justificativa: o FDD contradiz o código em `FDD.md:406` (F-02). Não há contradição de requisito com a transcrição: as 32 afirmações conferidas batem (seção 3, auditoria (a)). A leitura de "5 tentativas" é ambiguidade da própria reunião ([09:17] e [09:48]), tratada em F-03 — Correção sugerida: corrigir F-02.
- [X] Nenhum arquivo de código mencionado nos documentos é inexistente no repositório — Origem: Enunciado — Evidência: os 5 caminhos citados que não existem (`src/worker.ts`, `src/modules/webhooks`, `webhook.processor.ts`, `webhook.publisher.ts`) são arquivos novos, rotulados "novo" ou "nova entry-point" (V11).

---

## 3. Auditorias transversais (a a k)

- [X] **(a) Fabricação** — Evidência: 32 afirmações do PRD, RFC e FDD conferidas contra a transcrição (fala, falante e sentido); nenhuma inventada. Amostra: abaixo de 10 s [09:02 Marcos]; 2 s [09:09 Diego]; 1m/5m/30m/2h/12h e "quase 15 horas" [09:17 Diego]; "total 5 tentativas" [09:48 Larissa]; 24 h [09:21 Sofia]; vazamento em log [09:22 Diego]; 64KB [09:24 Larissa]; timeout de 10 s [09:42 Diego]; "Não manda items" [09:43 Diego]; `X-Timestamp` [09:44 Diego]; `X-Webhook-Id` [09:44 Sofia]; log de quem fez o replay [09:36 Sofia]; `requireRole` [09:36 Larissa]; últimos 100 [09:34 Marcos]; HTTPS [09:23 Sofia]; dois dias úteis [09:46 Sofia]; três sprints [09:46 Larissa]; fim de novembro [09:45 Marcos]; UUID [09:51 Larissa]; snapshot [09:52 Larissa]; `src/worker.ts` [09:11 Larissa]; `publishWebhookEvent` [09:41 Bruno]; 30 dias [09:08 Diego]; "observar e decidir depois" [09:39 Larissa]; "Só endpoints" [09:40 Larissa]; Stripe e GitHub [09:25 Diego]; e-mail fora de escopo [09:37 Larissa]; `customer_id` fora do JWT [09:32 Larissa]; "Aceitamos" [09:10 Larissa]. Os números e prazos atribuídos à reunião estão todos corretos (V7, V8).
- [X] **(b) Descartado ou adiado** — Evidência: busca por e-mail, rate limiting, dashboard, arquivamento, exactly-once, inbound e multi-worker em PRD, RFC, FDD e ADRs (V10): todas as ocorrências estão em "fora de escopo", alternativa rejeitada, limitação, risco com mitigação "observar" ou questão em aberto. Nenhuma como requisito, objetivo ou critério de aceite.
- [ ] **(c) Decisão versus proposta** — VIOLADO — Severidade: MAIOR — Justificativa: o FDD rotula bem as propostas (38). A exceção é a leitura de "5 tentativas": PRD e RFC a apresentam como decisão e o ADR-003 a deixa "Aceito" (F-03). A reunião diz "total 5 tentativas" em [09:48]; a leitura adotada gera 6 envios.
- [ ] **(d) Altura dos documentos e duplicação** — VIOLADO — Severidade: MENOR — Justificativa: o RFC não invade o FDD e o PRD quase não invade (itens já listados). A duplicação existe: a lista 1m/5m/30m/2h/12h aparece em PRD, RFC, ADR-003, FDD, Tracker e README, e a leitura de "5 tentativas" em ADR-003, FDD, README e Tracker. Foi essa repetição que exigiu o commit de realinhamento `2bf44e7` — Correção sugerida: manter a lista completa só no ADR-003 e no FDD §4.3 e linkar nos demais.
- [ ] **(e) Consistência numérica e terminológica** — VIOLADO — Severidade: MAIOR — Justificativa: todos os valores (retry, 2 s, 10 s, 64 KB, 24 h, 100, estados `PENDING/PROCESSING/FAILED/DELIVERED`, nomes de tabela) coincidem entre os documentos (V9). As divergências são de comportamento, não de valor: F-04 (`WEBHOOK_INVALID_URL` versus Zod) e o item de compatibilidade da API (§2.4).
- [X] **(f) Código** — Evidência: 20 afirmações de código conferidas (V12). Corretas: `TxClient = Prisma.TransactionClient`; `OrderService(orders, prisma)`; posição do gancho após `orderStatusHistory.create` e antes do `findUnique`; formato `ORD-NNNNNN` (`padStart(6)`); `base.service` fixo e `redactPaths` do logger; formato de erro `{ error: { code, message, details } }`; paginação `{ data, pagination }`; `P2002`/`P2025`; `BadRequestError`, `ConflictError` e `UnprocessableEntityError` aceitam código; enum `OrderStatus`; `engines.node >=20`; `createPrismaClient`; `buildControllers`; `Controllers`; `validate({ params, query, body })`; `server.ts` com SIGINT/SIGTERM; `OrderService.create` sem passar por `changeStatus`. Incorreta: "primeiro uso de `requireRole`" (F-02, registrada em 2.4).
- [ ] **(g) Tracker** — VIOLADO — Severidade: CRÍTICA (cobertura, F-01) e MENOR (tipos, fontes, IDs). Cobertura de IDs do PRD 31/31; % `TRANSCRICAO` 84,4%; linhas `CODIGO` 33; todos os pares e caminhos válidos. Os problemas estão em 2.6.
- [X] **(h) Links** — Evidência: 59 links relativos entre documentos, nenhum quebrado (V6).
- [X] **(i) Escopo da entrega** — Evidência: V3.
- [X] **(j) Honestidade do README** — Evidência: prompts exibidos idênticos aos arquivos (V16); iterações nº 1 e nº 2 confirmadas pelo git; a conferência do Tracker "por script" é confirmada por V13. As demais afirmações sobre o processo (subagente Explore, modo de planejamento, plano rejeitado, erro de referência no FDD corrigido antes do commit) não deixam rastro no git; ver seção 8.
- [X] **(k) Mapa de lacunas** — Evidência: percorridas as decisões fechadas e os requisitos da transcrição (outbox, polling, processo separado, ordenação, retry, DLQ, replay ADMIN, HMAC, rotação, HTTPS, 64 KB, at-least-once, módulo, erros, Pino, `PrismaClient` separado, CRUD, filtro na inserção, deliveries, timeout, payload, headers, prazo, revisão de segurança, UUID, snapshot). Todos estão no pacote. Nenhum requisito fechado ficou de fora.

---

## 4. Falhas consolidadas

| ID | Severidade | Onde | Resumo |
| --- | --- | --- | --- |
| F-01 | CRÍTICA | `docs/TRACKER.md` | Cobertura medida de 65% a 77%, abaixo dos 80% obrigatórios. |
| F-02 | CRÍTICA | `docs/FDD.md:406` | Diz que o replay seria o primeiro uso de `requireRole`; `user.routes.ts:15` já usa. |
| F-03 | MAIOR | `PRD.md` (FR-09, §3, §8, §11), `RFC.md:15`, `ADR-003:13` | "5 reenvios após o envio inicial" tratado como decisão; ADR "Aceito" e RFC sem a questão em aberto. |
| F-04 | MAIOR | `FDD.md:117`, §5.2, §7, §11.7 | `WEBHOOK_INVALID_URL` versus Zod, que vira `VALIDATION_ERROR`. |
| F-05 | MAIOR | `FDD.md` §4.2 e §12 | Processamento sequencial pode atrasar outros clientes; risco não registrado. |
| F-06 a F-17 | MENOR | vários | Ver 2.2 a 2.7 (data do RFC, meta "Zero", vazamento no PRD, PATCH sem response, compatibilidade da API, repetição entre documentos, ADR-006 × ADR-002, tipos e fontes do Tracker, IDs não navegáveis, README desatualizado). |

---

## 5. Inconsistências entre documentos

| Item | Documento A (trecho) | Documento B (trecho) | Gravidade |
| --- | --- | --- | --- |
| Contagem de tentativas | `TRANSCRICAO.md:282` [09:48] Larissa: "total 5 tentativas" | `PRD.md:82` PRD-FR-09: "até 5 vezes após o envio inicial" | MAIOR |
| Status de ADR-003 | `ADR-003:3` "Status: Aceito" | `ADR-003:13` "se os revisores entenderem que são 5 envios… este ADR deve ser revisado" | MAIOR |
| Interpretação a confirmar | `FDD.md:94` "[PROPOSTA] a confirmar" | `RFC.md:15` e `PRD.md:82` sem o rótulo e sem questão em aberto | MAIOR |
| Uso de `requireRole` | `FDD.md:406` "primeiro uso de `requireRole` em rota" | `src/modules/users/user.routes.ts:15` `requireRole('ADMIN')` | CRÍTICA |
| Origem do erro de URL | `FDD.md:117` "validada no schema Zod" | `FDD.md:372` "rejeitada com `WEBHOOK_INVALID_URL`" (Zod gera `VALIDATION_ERROR`, `error.middleware.ts:26`) | MAIOR |
| Contrato de `PATCH /orders/:id/status` | `FDD.md:359` "mantém request e response" | `FDD.md:54` falha de payload desfaz a mudança com `WEBHOOK_PAYLOAD_TOO_LARGE` | MENOR |
| Quantidade de prompts | `README.md:40` "Os seis prompts" | `docs/prompts/` com 7 arquivos | MENOR |
| IDs do Tracker | `TRACKER.md` `PRD-RISK-01`, `RFC-ALT-01`, `FDD-ERR-01` | `PRD.md`, `RFC.md`, `FDD.md` sem esses IDs | MENOR |
| Prazo ("fim do trimestre" e "fim de novembro") | `PRD.md:15` cita as duas datas, ambas da reunião | — (observação: a reunião não as reconcilia; o PRD também não) | MENOR |

---

## 6. Verificações automatizadas

Scripts em `/tmp/claude-1000/s/762718421022/scratchpad/` (`tracker_check.py`, `coverage.py`, `links_paths.py`); demais comandos executados na raiz do repositório.

| # | Verificação | Comando | Resultado |
| --- | --- | --- | --- |
| V1 | Arquivos do pacote existem | `git ls-files docs README.md` | PRD, RFC, FDD, TRACKER, 7 ADRs, índice e 7 prompts |
| V2 | Nomes e seções dos ADRs | `ls docs/adrs \| grep -E '^ADR-[0-9]{3}-[a-z0-9-]+\.md$'` e `grep` das 8 marcas por arquivo | 7 arquivos; 7/7 com as 8 marcas; 5 ADRs citam `src/` |
| V3 | Escopo do diff | `git diff --name-status e7f6311..HEAD` | só `README.md` e `docs/*` |
| V4 | Seções de PRD, RFC e FDD | `grep -n '^## ' docs/{PRD,RFC,FDD}.md` | PRD 12/12; RFC 8/8; FDD 13 (12 obrigatórias + modelo de dados) |
| V5 | Requisitos do PRD | `grep -oE '^\| PRD-FR-[0-9]+'` | 15 FR, 12 NFR, 4 OBJ |
| V6 | Links relativos | `links_paths.py` | 59 verificados, 0 quebrados |
| V7 | Timestamps e falantes | script Python (regex `09:\d\d` e `hh:mm Nome`) | 346 timestamps, 0 inexistentes; 223 pares, 0 falantes errados |
| V8 | Tamanho | `wc -w` | RFC 1.597, PRD 2.671, FDD 4.035 palavras |
| V9 | Consistência numérica | `grep -c` de 64 KB, 24 h, 12h, 100, 10 s e 2 s em cada documento | valores coincidentes; ocorrências presentes em PRD, RFC, FDD e Tracker |
| V10 | Descartados e vazamento de altura | `grep -i -E "e-mail\|rate limit\|dashboard\|arquiv\|exactly\|inbound\|multi"` e busca de `CREATE TABLE\|VARCHAR\|WEBHOOK_` no RFC | só em fora de escopo, alternativa, limitação ou questão em aberto; RFC sem DDL ou matriz |
| V11 | Caminhos citados | `links_paths.py` | 5 inexistentes, todos novos e rotulados; `docs/adrs/ADR-001` é abreviação no README |
| V12 | Fatos de código | leitura de `order.service.ts`, `http-errors.ts`, `auth.middleware.ts`, `error.middleware.ts`, `logger`, `routes`, `server.ts`, `package.json`, `schema.prisma` e `grep -rn requireRole src` | 19 de 20 corretas; 1 falsa (`user.routes.ts:15`) |
| V13 | Estrutura do Tracker | `tracker_check.py` | 211 linhas; 0 duplicados; 0 fora de 6 células; 178 `TRANSCRICAO` (84,4%); 33 `CODIGO`; 0 pares ou caminhos inválidos |
| V14 | Cobertura do Tracker | `coverage.py` (unidades enumeráveis versus linhas por prefixo) | 108 de 167 (64,7%); 76,7% no cenário mais favorável |
| V15 | IDs no documento de origem | script Python | 31 de 155 (só PRD); 31 de 31 IDs de FR, NFR e OBJ cobertos |
| V16 | README | `grep '^## ' README.md` e comparação dos blocos ```text com `docs/prompts/` | 6 seções; prompts 01 e 05 idênticos |
| V17 | Histórico | `git show --stat 2bf44e7`; `git show e7f6311:docs/adrs/README.md` | iteração nº 1 e nº 2 do README confirmadas |

---

## 7. Plano de correção

| Prioridade | Falha | Arquivo | Ação | Esforço (estimativa do revisor) |
| --- | --- | --- | --- | --- |
| CRÍTICA | F-02 | `docs/FDD.md` §13 | Remover "primeiro uso de `requireRole`" e citar `user.routes.ts` como uso existente | P |
| CRÍTICA | F-01 | `docs/TRACKER.md` | Acrescentar cerca de 45 linhas para critérios de aceitação do PRD, objetivos, resiliência, riscos e critérios do FDD, cenários e dependências do PRD; reconferir com `coverage.py` até ≥ 80% | M |
| MAIOR | F-03 | `ADR-003`, `RFC.md` §6, `PRD.md` | Decidir a contagem com Larissa e Diego, ou adicionar Q11 no RFC e o rótulo "leitura a confirmar" no PRD e no status do ADR-003 | P |
| MAIOR | F-04 | `docs/FDD.md` §5.1, §5.2, §11 | Definir onde `WEBHOOK_INVALID_URL` é lançado, ou alinhar o critério nº 7 a `VALIDATION_ERROR` | P |
| MAIOR | F-05 | `docs/FDD.md` §4.2 e §12; `RFC.md` §7 | Registrar o risco de bloqueio entre clientes e uma mitigação | P |
| MENOR | F-06 a F-17 | vários | Itens de 2.2 a 2.7: data do RFC, rótulo "derivada" em PRD-OBJ-04, vazamento no PRD, JSON de resposta do PATCH, compatibilidade da API, reduzir repetições, ADR-006 × ADR-002, tipos e fontes do Tracker, IDs nos documentos, README | M (conjunto) |

---

## 8. Limites desta revisão

- **Não verificável pelo repositório:** o README afirma o uso de um subagente Explore, do modo de planejamento, de um plano inicial rejeitado e de uma correção de referência cruzada no FDD feita antes do commit. Nada disso deixa rastro no git. Não encontrei contradição, mas não confirmei.
- **Cobertura do Tracker:** "item identificável" não tem definição objetiva no enunciado. Usei 167 unidades enumeráveis (linhas de tabela e listas numeradas) e um cenário favorável que soma ADRs e fluxos. Outra enumeração pode mover o número alguns pontos, mas os dois cenários ficam abaixo de 80%.
- **Tamanho do RFC em páginas:** estimado por contagem de palavras (cerca de 500 por página).
- **Julgamento humano:** F-05 e a avaliação de "altura" de cada documento dependem de julgamento do revisor. O restante foi verificado por script ou por citação literal.
- **Semântica do Tracker:** todos os pares timestamp e falante foram conferidos por script. A adequação do sentido foi conferida por amostra (cerca de 30 linhas), não nas 211.
- **Não executei** os testes da aplicação nem avaliei a viabilidade de compilação do que o FDD propõe; a revisão é documental.
- **Esta revisão não alterou nenhum documento do pacote.** O único arquivo criado é `docs/REVISAO.md`.
