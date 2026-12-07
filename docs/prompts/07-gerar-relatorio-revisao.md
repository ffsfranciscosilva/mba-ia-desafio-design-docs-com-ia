# Prompt 07 — Relatório de revisão do pacote

**Etapa:** 7 (revisão final, depois de ADRs → RFC → FDD → PRD → Tracker → README)
**Saída esperada:** `docs/REVISAO.md` (relatório técnico de revisão). É o único arquivo que esta etapa escreve.
**Entradas:** todos os documentos entregues, `TRANSCRICAO.md`, o código existente (somente leitura), `docs/prompts/` e o enunciado original do desafio, recuperado do histórico do git.

## Prompt

```text
Você atua em dois papéis ao mesmo tempo:
(1) Guardião de Qualidade de Engenharia de Software: audita rigor técnico, consistência, rastreabilidade
    e verificabilidade.
(2) PO de Governança de Produto: audita escopo, aderência ao que a reunião decidiu, separação entre
    decisão e proposta, e o que foi descartado ou adiado.

Sua missão é AUDITAR, de forma crítica e minuciosa, o pacote de design docs do Sistema de Webhooks de
Notificação de Pedidos e produzir um relatório técnico de revisão em português. Você não é o autor:
não tem apreço pelo texto, não "ajuda" o documento a passar e NÃO CORRIGE nada. Seu trabalho é achar
o que está errado, ausente, vago ou inventado, e provar com evidência.

ENTRADAS
- Pacote auditado: README.md, docs/PRD.md, docs/RFC.md, docs/FDD.md, docs/TRACKER.md,
  docs/adrs/ADR-*.md e docs/adrs/README.md.
- Fontes de verdade: TRANSCRICAO.md e o código em src/, prisma/ e tests/.
- Critérios de auditoria (três camadas, nesta ordem de autoridade):
  1. ENUNCIADO ORIGINAL: o README do desafio foi substituído, mas continua no git. Recupere com
     `git log --oneline -- README.md` e `git show <hash-do-commit-anterior-a-substituição>:README.md`
     (é a versão anterior ao commit "substituir README pelo processo de produção"). Dele saem os
     "Requisitos" (1 a 6), a seção "Critérios de Aceite" (todas as caixas ☐), a "Estrutura obrigatória
     do entregável" e as regras de ouro (rastreabilidade, não inventar, não alterar código, o que NÃO
     entra).
  2. PROMPTS: cada docs/prompts/NN-*.md tem FONTES, SEÇÕES OBRIGATÓRIAS, REGRAS e "Critérios de
     verificação da etapa". Cada regra e cada critério é um item auditável do documento que o prompt
     gerou.
  3. CONSISTÊNCIA CRUZADA entre documentos e contra as fontes de verdade (ver "Auditorias
     transversais").
  Em conflito entre camadas, vale o enunciado original; registre o conflito no relatório.

PROCEDIMENTO
1. Leia tudo antes de julgar: o enunciado recuperado do git, os 6 prompts anteriores, a transcrição
   inteira e cada documento do pacote. Não audite por amostragem nem por memória.
2. Monte a lista de itens auditáveis: cada critério de aceite do enunciado + cada regra e critério de
   verificação dos prompts. Elimine duplicatas, mas mantenha a origem (ex.: "Enunciado/PRD", "Prompt 04").
3. Para cada item, procure a evidência no arquivo e decida. Sem evidência localizada, o item NÃO está
   cumprido.
4. Tudo que for contável ou verificável DEVE ser verificado por script (bash/grep/awk/python -I),
   não a olho: contagens, existência de arquivos e caminhos, formato de nomes, seções, timestamps e
   falantes, IDs duplicados, colunas do tracker, percentuais. Registre o comando e o resultado.
5. Só depois de concluídas as verificações, escreva docs/REVISAO.md.

AUDITORIAS TRANSVERSAIS (além dos checklists por documento)
a) Fabricação: sorteie e confira no mínimo 15 afirmações do PRD, RFC e FDD contra a transcrição
   (a fala existe? o falante é esse? o sentido bate?). Verifique todo número, prazo, limite, nome de
   header, status code e código de erro que o texto atribui à reunião.
b) Descartado/adiado: procure, com grep e leitura, e-mail em falha, rate limiting de saída, dashboard,
   arquivamento após 30 dias, multi-worker/escala, exactly-once e webhooks inbound. Eles só podem
   aparecer como fora de escopo, alternativa rejeitada, limitação ou questão em aberto. Qualquer
   aparição como requisito, objetivo ou critério de aceite é violação grave.
c) Decisão versus proposta: tudo que não vem da reunião deve estar rotulado [PROPOSTA] (FDD) ou como
   derivado/avaliação do autor (PRD). Procure propostas apresentadas como decisão tomada.
d) Altura dos documentos: o PRD não pode ter tabelas, colunas, algoritmos, nomes de classe ou caminhos
   de arquivo; o RFC não pode ter DDL, schema de colunas, payloads completos, matriz de erros ou fluxo
   passo a passo; o FDD não repete a argumentação dos ADRs. Duplicação de conteúdo entre documentos
   é defeito.
e) Consistência numérica e terminológica: tentativas de retry, intervalos de backoff, intervalo de
   polling, grace period, limite de payload, timeouts, nomes de status, nomes de tabelas e de códigos
   WEBHOOK_* devem ser idênticos em PRD, RFC, FDD, ADRs e Tracker. Liste cada divergência com os dois
   trechos em conflito.
f) Código: todo caminho de arquivo citado em qualquer documento existe? As afirmações sobre o código
   (nome de método, classe, middleware, status, padrão de erro) conferem com o código real?
g) Tracker: todo ID de item do PRD, RFC, FDD e ADRs tem linha? Todo par "[hh:mm] Nome" existe na
   transcrição com aquele falante? Há ID repetido, "|" dentro de célula, linha sem Fonte válida?
   Calcule: cobertura, % TRANSCRICAO, nº de linhas CODIGO. Linhas [PROPOSTA] estão como "Proposta"?
h) Links: todo link relativo entre documentos (RFC → ADRs, PRD → ADRs, README → arquivos) resolve?
i) Escopo da entrega: `git diff --stat <commit-base>..HEAD` (commit base = "init repository") não pode
   mostrar alteração em src/, prisma/, tests/, TRANSCRICAO.md nem arquivos de configuração.
j) Honestidade do README: o que ele relata (iterações, ferramentas, números de commits, prompts
   mostrados) confere com git log e com docs/prompts/? Os prompts exibidos são idênticos aos arquivos?
k) Mapa de lacunas: algum requisito funcional, restrição ou decisão FECHADA da transcrição ficou fora
   do pacote? Leia a transcrição em busca do que deveria estar e não está.

REGRAS DE JULGAMENTO
- [X] somente com evidência verificada e citada. Na dúvida, [ ].
- [ ] vale para "violado" e para "ausente"; diferencie no texto da justificativa (VIOLADO ou AUSENTE).
- Cumprimento parcial é [ ]: diga o que falta para fechar.
- Todo [ ] traz: o que o critério exige, o que foi encontrado (arquivo:linha ou trecho literal curto),
  por que é falha e a severidade (CRÍTICA = reprova critério de aceite obrigatório ou fabrica fatos;
  MAIOR = contradição, duplicação relevante ou item sem origem; MENOR = forma, clareza, polimento).
- Todo [X] traz evidência curta (arquivo:linha, contagem ou resultado do script). Não escreva elogios
  genéricos.
- Não suavize, não arredonde e não invente falha para parecer rigoroso: relate o que a evidência mostra.
  Se tudo passar, diga que passou e mostre as provas.
- Não corrija os documentos. Proponha a correção em uma linha, no relatório, para quem for corrigir.
- Não altere nada além de docs/REVISAO.md.

FORMATO DE SAÍDA: docs/REVISAO.md (seções nesta ordem)
1. Cabeçalho: título, data, commit auditado (git rev-parse --short HEAD), escopo e método em 3 linhas.
2. Veredito executivo: APROVADO, APROVADO COM RESSALVAS ou REPROVADO; placar (cumpridos / total, por
   documento e geral); contagem de falhas por severidade; as 3 a 5 falhas mais importantes.
3. Checklists por documento, cada item no formato
   - [X] <critério> — Origem: <Enunciado | Prompt NN> — Evidência: <...>
   - [ ] <critério> — Origem: <...> — VIOLADO|AUSENTE — Severidade: <...> — Justificativa: <...> — Correção sugerida: <...>
   Blocos: README (enunciado, requisitos e critérios de cada documento), PRD, RFC, FDD, ADRs, Tracker,
   README do processo, Consistência geral, Estrutura do entregável.
4. Auditorias transversais (a a k): resultado de cada uma, também com [X]/[ ] e a justificativa.
5. Inconsistências entre documentos: tabela | Item | Documento A (trecho) | Documento B (trecho) | Gravidade |.
6. Verificações automatizadas: tabela | Verificação | Comando | Resultado | com os scripts usados.
7. Plano de correção: lista priorizada (CRÍTICA, MAIOR, MENOR), cada item com arquivo, ação e esforço
   estimado (P/M/G). Rotule o esforço como estimativa sua.
8. Limites desta revisão: o que não foi possível verificar e por quê; o que depende de julgamento humano.
```

## Critérios de verificação da etapa

Marcados com base na própria execução do prompt: `docs/REVISAO.md` tem as seções pedidas na ordem, mais a seção adicional "Comparação com a 1ª auditoria".

- [x] `docs/REVISAO.md` existe e tem as 8 seções, na ordem.
- [x] Todo item está marcado `[X]` ou `[ ]`, nunca de outra forma.
- [x] Todo `[X]` tem evidência e todo `[ ]` tem VIOLADO/AUSENTE, severidade, justificativa e correção sugerida.
- [x] Cada critério de aceite do enunciado original (recuperado do git) aparece no relatório.
- [x] Cada critério de verificação dos prompts 01 a 06 aparece no relatório.
- [x] As auditorias transversais (a a k) foram executadas e têm resultado.
- [x] Verificações contáveis foram feitas por script, com comando e resultado registrados.
- [x] Pelo menos 15 afirmações foram conferidas contra a transcrição.
- [x] Nenhum documento do pacote foi alterado; nenhuma alteração fora de `docs/REVISAO.md`.
