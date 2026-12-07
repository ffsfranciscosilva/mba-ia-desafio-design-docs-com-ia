# 📐 Design Docs com IA: Webhooks de Notificação de Pedidos

![Claude Code](https://img.shields.io/badge/Claude%20Code-Sonnet%205.5-D97757)
![Docs](https://img.shields.io/badge/docs-PRD%20%C2%B7%20RFC%20%C2%B7%20FDD%20%C2%B7%207%20ADRs%20%C2%B7%20Tracker-blue)
![Auditoria](https://img.shields.io/badge/auditoria-102%2F102-brightgreen)

> Desafio técnico do **MBA em IA da Full Cycle**: transformar a transcrição de uma reunião técnica e o código de um OMS existente em um pacote de design docs. O enunciado original foi substituído por este README e continua no histórico do git (`git log -- README.md`).

```
TRANSCRICAO.md + código (src/, prisma/)  →  ADRs → RFC → FDD → PRD → Tracker → README → Revisão
```

## 🎯 Sobre o desafio

A tarefa era transformar uma reunião técnica de ~55 minutos (`TRANSCRICAO.md`) e o código de um Order Management System em um **pacote de design docs**: PRD, RFC, FDD, ADRs e um Tracker de rastreabilidade, mais um relatório de revisão que audita o pacote. A feature é um sistema de webhooks de saída que avisa clientes B2B quando o status de um pedido muda, em menos de 10 segundos.

A entrega é puramente documental: nenhum arquivo de `src/`, `prisma/`, `tests/` ou de configuração foi alterado, e `TRANSCRICAO.md` ficou intacta. O ponto central era a disciplina: tudo rastreável à transcrição ou ao código, documentos que não se repetem (cada um opera numa altura) e nada do que foi descartado ou adiado virando requisito.

## 🧰 Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| **Claude Code** (Claude Sonnet 5.5) | Principal. Leu transcrição e código, escreveu os documentos, rodou as verificações em script, auditou o pacote e fez os commits |
| **Subagente Explore** | Uma vez, no início e em modo somente leitura: mapeou o repositório, resumiu o enunciado e levantou lacunas nas entradas |
| **Modo de planejamento** | Consolidou a exploração num plano antes de editar arquivos |

Não usei outras ferramentas de IA. A auditoria foi feita pelo mesmo agente que gerou os documentos; uma revisão humana externa continua útil.

## 🔄 Workflow adotado

Uma etapa por vez, **um commit por etapa**, cada uma com o **prompt salvo em arquivo** em [`docs/prompts/`](docs/prompts/). Defini esse formato ao rejeitar o plano inicial da IA.

```mermaid
flowchart LR
    X[Exploração] --> A[01 ADRs] --> R[02 RFC] --> F[03 FDD] --> P[04 PRD] --> T[05 Tracker] --> M[06 README] --> V[07 Revisão]
    V -->|falhas| C[Correção] --> V
```

| Etapa | Por que nessa ordem |
| --- | --- |
| Exploração (sem escrever) | Estrutura, requisitos do enunciado, transcrição, convenções do código e lacunas |
| ADRs | As decisões isoladas são a base dos demais documentos |
| RFC | Proposta em nível de arquitetura, linkando os ADRs |
| FDD | Detalhe de implementação, lendo o código real |
| PRD | Último dos documentos de conteúdo, com o escopo estável, sem repetir o FDD |
| Tracker | Liga cada item à origem, com validação por script |
| README | Relata o que de fato aconteceu |
| Revisão | Duas auditorias com `[X]`/`[ ]` e justificativa por item, relatório em [`docs/revisao/REVISAO.md`](docs/revisao/REVISAO.md) |

Regras aplicadas em todos os prompts:
- **Fontes fechadas:** só a transcrição e o código, sem conhecimento externo.
- **Altura de cada documento declarada**, com o que não pode aparecer (SQL e colunas no RFC, por exemplo).
- **`[PROPOSTA]`** para o que é necessário mas a reunião não definiu.
- **Lista explícita do que foi descartado ou adiado**, para a IA não o transformar em requisito.
- **Critérios de verificação só no relatório de revisão**, não repetidos nos prompts.

## 📝 Prompts customizados

Os sete prompts completos estão em `docs/prompts/`. Dois deles, como foram usados:

<details>
<summary><b>Prompt dos ADRs</b> · <code>docs/prompts/01-gerar-adrs.md</code></summary>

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
</details>

<details>
<summary><b>Prompt do Tracker</b> · <code>docs/prompts/05-gerar-tracker.md</code></summary>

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
</details>

## 🔧 Iterações e ajustes

**6 gerações, 1 rodada de alinhamento entre documentos e 2 auditorias finais, com correção entre elas.** O que a IA errou ou deixou superficial:

1. **"5 tentativas" não fechava.** Copiei dos ADRs "5 tentativas, backoff 1m/5m/30m/2h/12h, quase 15 horas" sem checar a conta: os cinco intervalos somam 14h36m, o que exige envio inicial + 5 reenvios (6 envios). Registrei a leitura como **interpretação** no ADR-003 e alinhei RFC, PRD e FDD.
2. **Nomenclatura de ADR contradizia o enunciado.** O README da pasta sugeria `0001-titulo.md`; segui `ADR-NNN-titulo-em-kebab-case.md`.
3. **Plano inicial rejeitado.** A IA propôs executar tudo de uma vez; exigi etapas, um commit por etapa e prompts em arquivos.
4. **Referência cruzada errada no FDD** (replay apontava para a 5.7, e estava na 5.10), achada ao reler antes do commit.
5. **Lacunas que a IA não deveria preencher em silêncio** (rota da rotação de secret, tabela de entregas, formato de `X-Signature`, evento na criação do pedido): viraram `[PROPOSTA]` ou questões em aberto do RFC.
6. **A 1ª auditoria reprovou o pacote** (commit `544b841`, 78 de 102 itens). O FDD dizia que o replay seria o "primeiro uso de `requireRole`", mas `src/modules/users/user.routes.ts` já o usa; o Tracker cobria cerca de 65% (mínimo de 80%); "5 tentativas" estava como fato no PRD e no RFC; `WEBHOOK_INVALID_URL` contradizia a validação por Zod do mesmo FDD; e faltava o risco de bloqueio entre clientes. Corrigi tudo e registrei a contagem de tentativas como Q11 do RFC.
7. **A 2ª auditoria achou só falhas menores:** IDs do Tracker ausentes dos documentos e alternativas e consequências dos ADRs sem linha no Tracker. Corrigidas, o resultado foi 102 de 102. Também removi as seções de critérios dos prompts, mantendo-as só no relatório, e movi o relatório para `docs/revisao/`.

## 🧭 Como navegar a entrega

| # | Arquivo | Conteúdo |
| --- | --- | --- |
| 1 | [`docs/PRD.md`](docs/PRD.md) | Por que e o quê: problema, escopo, requisitos, métricas, riscos |
| 2 | [`docs/RFC.md`](docs/RFC.md) | Proposta técnica, alternativas e questões em aberto |
| 3 | [`docs/adrs/`](docs/adrs/README.md) | `ADR-001` a `ADR-007`: outbox no MySQL, worker com polling, retry e DLQ, HMAC-SHA256, at-least-once, reuso de padrões, payload em snapshot |
| 4 | [`docs/FDD.md`](docs/FDD.md) | Como construir: fluxos, contratos, erros, integração com o código |
| 5 | [`docs/TRACKER.md`](docs/TRACKER.md) | De onde veio cada item (316 linhas, cobertura de 99,6%) |
| 6 | [`docs/revisao/REVISAO.md`](docs/revisao/REVISAO.md) | Veredito, checklists e verificações da auditoria |
| 7 | [`docs/prompts/`](docs/prompts/) | `01-gerar-adrs.md` a `07-gerar-relatorio-revisao.md` |

## 💡 O que aprendi

- **A IA copia a frase sem conferir a conta.** O "5 tentativas" só apareceu quando o FDD exigiu detalhar o retry. Por isso as checagens numéricas e de rastreabilidade (timestamps, falantes, caminhos, links) rodam em script, não a olho.
- **Auditar achou o que gerar não achou.** Uma afirmação falsa sobre o código só apareceu na auditoria, que confere o texto contra os arquivos reais.
- **Ambiguidade da reunião não se resolve em silêncio.** Quando a transcrição diz duas coisas, o documento registra a leitura adotada e abre uma questão para os revisores.

## ⚠️ Em aberto

Dependem de decisão dos revisores (Larissa, Bruno e Diego) e estão sinalizadas nos documentos:
- A contagem de "5 tentativas" (RFC, Q11).
- Onde nasce `WEBHOOK_INVALID_URL`: no service ou no Zod.
- A mitigação do bloqueio entre clientes (envio sequencial com timeout de 10 s).

As demais propostas `[PROPOSTA]` do FDD (prefixo `/api/v1`, rota de rotação de secret, tabela de entregas, assinatura na janela de 24h) também aguardam validação.

## 👨‍💻 Autor

**Francisco Ferreira Silva**, aluno do MBA em IA da Full Cycle.

[![GitHub](https://img.shields.io/badge/GitHub-ffsfranciscosilva-181717?logo=github)](https://github.com/ffsfranciscosilva)
