# Design Docs com IA: Sistema de Webhooks de Notificação de Pedidos

> O enunciado original do desafio foi substituído por este documento e continua no histórico do git (`git log -- README.md`).

## Sobre o desafio

A tarefa era transformar a transcrição de uma reunião técnica de ~55 minutos (`TRANSCRICAO.md`) e o código de um Order Management System já existente em um **pacote de design docs**: PRD, RFC, FDD, ADRs e um Tracker de rastreabilidade, mais um relatório de revisão que audita o pacote. A feature discutida é um sistema de webhooks de saída que avisa clientes B2B quando o status de um pedido muda, em menos de 10 segundos.

A entrega é puramente documental: nenhum arquivo de `src/`, `prisma/`, `tests/` ou de configuração foi alterado, e `TRANSCRICAO.md` ficou intacta. O ponto central era a disciplina: tudo precisa ser rastreável à transcrição ou ao código, os documentos não podem se repetir (cada um opera numa altura diferente) e o que foi descartado ou adiado na reunião não pode virar requisito.

## Ferramentas de IA utilizadas

- **Claude Code (modelo Claude Sonnet 5.5)**: ferramenta principal. Leu a transcrição e o código, escreveu todos os documentos, rodou as verificações em script, auditou o próprio pacote e fez os commits. A auditoria foi feita pelo mesmo agente que gerou os documentos; uma revisão humana externa continua útil.
- **Subagente Explore do Claude Code**: usado uma vez, no início, em modo somente leitura, para mapear a estrutura do repositório, resumir o enunciado e levantar lacunas e ambiguidades nas entradas antes de escrever qualquer documento.
- **Modo de planejamento do Claude Code**: usado para consolidar a exploração num plano antes de editar arquivos.

Não usei outras ferramentas de IA.

## Workflow adotado

O trabalho foi feito **passo a passo, uma etapa por vez, com um commit por etapa**, e cada etapa tem o **prompt salvo em um arquivo** em `docs/prompts/`, de onde foi executada. Essa forma de trabalhar foi definida por mim ao revisar o plano inicial.

1. **Exploração** (sem escrever nada): estrutura do repositório, requisitos do enunciado, conteúdo da transcrição, convenções do código e lacunas.
2. **ADRs** (`docs/prompts/01-gerar-adrs.md`): primeiro as decisões isoladas, porque são a base dos demais documentos.
3. **RFC** (`02-gerar-rfc.md`): a proposta em nível de arquitetura, linkando os ADRs.
4. **FDD** (`03-gerar-fdd.md`): o detalhamento de implementação, lendo o código real para a seção de integração.
5. **PRD** (`04-gerar-prd.md`): por último entre os documentos de conteúdo, já com o escopo estável, para falar de produto sem repetir o FDD.
6. **Tracker** (`05-gerar-tracker.md`): depois dos documentos, para ligar cada item à origem, com validação por script.
7. **README** (`06-gerar-readme.md`): para relatar o que de fato aconteceu.
8. **Revisão final** (`07-gerar-relatorio-revisao.md`): auditoria do pacote contra os critérios do enunciado e as regras dos prompts, com `[X]`/`[ ]` e justificativa por item, relatório em `docs/revisao/REVISAO.md`. Rodei duas auditorias, com correção entre elas.

Regras que apliquei em todos os prompts:
- **Fontes fechadas:** só a transcrição e o código, sem conhecimento externo sobre "como webhooks costumam ser feitos".
- **Altura de cada documento declarada** no prompt, com o que não pode aparecer (por exemplo, SQL e colunas no RFC).
- **Rótulo `[PROPOSTA]`** para tudo o que é necessário para implementar, mas que a reunião não definiu.
- **Lista explícita do que foi descartado ou adiado**, para a IA não transformar esses itens em requisitos.
- **Critérios de verificação só no relatório de revisão**, não repetidos nos prompts.

## Prompts customizados

Os sete prompts completos estão em `docs/prompts/`. Dois deles, como foram usados:

### Prompt dos ADRs (`docs/prompts/01-gerar-adrs.md`)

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

### Prompt do Tracker (`docs/prompts/05-gerar-tracker.md`)

```text
Você é um analista de qualidade documental. Produza docs/TRACKER.md, uma tabela markdown de
rastreabilidade que liga cada item registrado nos documentos à sua origem. O tracker existe para
proteger o pacote contra alucinação: se um item não consegue ser ligado a uma fonte, ele não deveria
estar no documento.

FORMATO (obrigatório, exatamente estas colunas)
| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
- ID: identificador estável e único. Reuse os IDs que já existem nos documentos (PRD-FR-01, PRD-NFR-01,
  PRD-OBJ-01, PRD-OOS-01, PRD-RISK-01) e crie IDs coerentes para o resto (RFC-ALT-01, RFC-Q-01,
  FDD-CONTRATO-01, FDD-ERR-01, ADR-003-DEC-01 ...).
- Documento: caminho do arquivo onde o item aparece, em crases.
- Tipo: Requisito Funcional, Requisito Não Funcional, Decisão, Restrição, Trade-off, Alternativa,
  Questão em aberto, Risco, Contrato, Erro, Integração, Fora de escopo, Proposta, entre outros.
- Conteúdo (resumo): uma linha.
- Fonte: somente TRANSCRICAO ou CODIGO.
- Localização: para TRANSCRICAO, "[hh:mm] Nome" com o falante que de fato disse aquilo; para CODIGO,
  o caminho de um arquivo que exista no repositório.

PROCEDIMENTO
1. Percorra cada documento (PRD, RFC, FDD e cada ADR) e liste os itens identificáveis: requisitos,
   decisões, restrições, alternativas, trade-offs, riscos, questões em aberto, contratos, erros,
   pontos de integração.
2. Para cada item, encontre a fala ou o arquivo de origem. Cite o par timestamp + falante, e confira
   que ele existe literalmente na transcrição.
3. Itens marcados [PROPOSTA] nos documentos NÃO têm origem na reunião. Registre-os com Tipo "Proposta"
   e aponte o ponto da transcrição ou do código que os motiva (por exemplo, o requisito que exige o
   endpoint cujo caminho foi proposto). Não os apresente como decisão.
4. Se um item não tiver origem, não o esconda: sinalize como inconsistência para correção no documento.

CRITÉRIOS (verifique por script, não a olho)
- Cobertura de pelo menos 80% dos itens identificáveis.
- Pelo menos 70% das linhas com Fonte TRANSCRICAO e timestamp no formato [hh:mm] Nome.
- Pelo menos 5 linhas com Fonte CODIGO e caminho real.
- Todo par timestamp+falante existe em TRANSCRICAO.md; todo caminho de CODIGO existe no repositório.
- Nenhum ID repetido; nenhum caractere "|" dentro de células.
- Não altere nada fora de docs/.
```

## Iterações e ajustes

O processo teve **uma geração por documento, uma rodada de alinhamento entre documentos e duas auditorias finais, com correção entre elas** (6 gerações, 1 alinhamento e 2 auditorias). Os momentos em que algo precisou ser corrigido:

1. **"5 tentativas" não fechava com o total citado na reunião.** Nos ADRs, escrevi "5 tentativas, backoff 1m/5m/30m/2h/12h, quase 15 horas" copiando a fala da reunião. Ao detalhar o fluxo de retry no FDD, a conta não fechava: 1m + 5m + 30m + 2h + 12h = 14h36m são cinco intervalos, o que exige o envio inicial mais 5 reenvios (6 envios), e não 5 envios no total. A IA tinha reproduzido a frase sem checar a aritmética. Corrigi o ADR-003 para registrar essa leitura como **interpretação** (a reunião não a explicita), e alinhei o RFC, o PRD e o FDD ao mesmo texto. O FDD continua marcando a leitura como proposta a confirmar.
2. **Sugestão de nomenclatura de ADR no repositório contradizia o enunciado.** `docs/adrs/README.md` sugeria `0001-titulo-da-decisao.md`, enquanto o desafio exige `ADR-NNN-titulo-em-kebab-case.md`. Segui o enunciado e atualizei o README da pasta com a convenção correta e um índice.
3. **Plano inicial rejeitado.** A IA propôs executar o pacote de uma vez. Rejeitei e pedi etapas separadas, um commit por etapa e os prompts em arquivos. Isso mudou o workflow e gerou os arquivos de `docs/prompts/`.
4. **Referência cruzada errada no FDD.** O fluxo de replay citava a seção 5.7, mas o endpoint de replay estava na 5.10; uma frase da matriz de erros também ficou truncada. Encontrei ao reler o documento depois de escrito e corrigi antes do commit.
5. **Lacunas da reunião que a IA não deveria preencher em silêncio.** A exploração inicial apontou o que a transcrição não define: caminho da rotação de secret, tabela do histórico de entregas, formato de `X-Signature`, evento na criação do pedido, entre outros. Em vez de resolvê-las como se fossem decisões, os documentos as marcam como `[PROPOSTA]` ou como questões em aberto do RFC (itens 7 a 10), e o Tracker as registra com Tipo "Proposta".
6. **A 1ª auditoria reprovou o pacote** (commit `544b841`, 78 de 102 itens). O FDD dizia que o replay seria o "primeiro uso de `requireRole`", mas `src/modules/users/user.routes.ts` já o usa; a cobertura do Tracker era de cerca de 65%, abaixo dos 80% exigidos; "5 tentativas" estava como fato no PRD e no RFC; e `WEBHOOK_INVALID_URL` contradizia a validação por Zod do mesmo FDD. Também apontou a falta do risco de bloqueio entre clientes (envio sequencial com timeout de 10 s). Corrigi tudo, registrei a contagem de tentativas como Q11 do RFC e cobri o Tracker (99,6% no fim).
7. **A 2ª auditoria achou só falhas menores**: IDs do Tracker que não apareciam nos documentos, alternativas e consequências dos ADRs sem linha no Tracker, e checklists nos prompts. Fechei as duas primeiras. Na terceira, decidi remover as seções de critérios dos prompts e deixá-los apenas no relatório, e movi o relatório para `docs/revisao/`. Resultado: 102 de 102 itens, veredito APROVADO.

A conferência do Tracker foi feita por script: todo par `[hh:mm] Nome` existe na transcrição com o falante correto, e todo caminho de código existe no repositório.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/PRD.md`](docs/PRD.md): por que e o quê (problema, escopo, requisitos, métricas, riscos).
2. [`docs/RFC.md`](docs/RFC.md): a proposta técnica, as alternativas e as questões em aberto.
3. [`docs/adrs/`](docs/adrs/README.md): cada decisão isolada, com índice em `docs/adrs/README.md`.
4. [`docs/FDD.md`](docs/FDD.md): como construir (fluxos, contratos, erros, integração com o código).
5. [`docs/TRACKER.md`](docs/TRACKER.md): de onde veio cada item.
6. [`docs/revisao/REVISAO.md`](docs/revisao/REVISAO.md): relatório da auditoria do pacote (veredito, checklists e verificações).
7. [`docs/prompts/`](docs/prompts/): os prompts de cada etapa.

| Arquivo | Conteúdo |
| --- | --- |
| `docs/PRD.md` | Produto e negócio |
| `docs/RFC.md` | Arquitetura e questões em aberto |
| `docs/adrs/` (`ADR-001-…` a `ADR-007-…`) | Outbox no MySQL, worker com polling, retry e DLQ, HMAC-SHA256, at-least-once, reuso de padrões, payload em snapshot |
| `docs/FDD.md` | Implementação |
| `docs/TRACKER.md` | Rastreabilidade |
| `docs/revisao/REVISAO.md` | Relatório de revisão do pacote |
| `docs/prompts/01-gerar-adrs.md` a `07-gerar-relatorio-revisao.md` | Prompts usados |

O que ficou em aberto de propósito, para os revisores: a contagem de "5 tentativas" (RFC, Q11), onde nasce `WEBHOOK_INVALID_URL` (service ou Zod) e a mitigação do bloqueio entre clientes. As demais propostas `[PROPOSTA]` do FDD (prefixo `/api/v1`, rota de rotação de secret, tabela de entregas, assinatura na janela de 24h) também aguardam validação.
