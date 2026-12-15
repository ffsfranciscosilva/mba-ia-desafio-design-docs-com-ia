# PRD — Sistema de Webhooks de Notificação de Pedidos

> `[hh:mm]` refere-se à `TRANSCRICAO.md`. Este documento responde "por que e o quê". A proposta técnica está no [RFC](RFC.md), a especificação de implementação no [FDD](FDD.md) e as decisões individuais nos [ADRs](adrs/README.md).

## 1. Resumo e contexto da feature

A plataforma de gestão de pedidos passará a **avisar automaticamente os clientes B2B quando o status de um pedido muda**, por meio de webhooks de saída. Hoje não existe nenhum mecanismo de notificação externa: os clientes precisam consultar a API repetidamente para saber se algo mudou [09:00 Marcos].

A feature nasceu de um pedido formal de três clientes: Atlas Comercial, MaxDistribuição e Nova Cargo [09:00 Marcos]. O fluxo é somente de saída: eles recebem notificações e não enviam nada para a plataforma [09:02 Marcos].

## 2. Problema e motivação

**Problema.** Os três clientes consultam `GET /orders` de tempos em tempos para detectar mudanças. Segundo o PM, isso deixa a integração **lenta e cara** para eles [09:00 Marcos]. `PRD-PROB`

**Motivação de negócio.** A Atlas sugeriu que, se a entrega não ocorrer até o fim do trimestre, pode migrar para um concorrente [09:00 Marcos]. A Atlas pediu a entrega para o fim de novembro [09:45 Marcos]. `PRD-MOT`

**O que "tempo real" significa para o cliente.** Qualquer coisa abaixo de 10 segundos. O que importa é não ficar pendurado e não precisar atualizar manualmente [09:02 Marcos].

## 3. Público-alvo e cenários de uso

**Público-alvo**
- **Clientes B2B integradores** (Atlas Comercial, MaxDistribuição, Nova Cargo): recebem as notificações nos próprios sistemas [09:00 Marcos].
- `PRD-CEN-01` **Usuários da plataforma que representam o cliente**: cadastram e gerenciam os webhooks pela API, autenticados com o JWT do sistema [09:32 Marcos].
- **Administradores da plataforma**: reprocessam notificações que falharam [09:36 Sofia].
- `PRD-CEN-02` **Time de produto**: documenta a integração no portal de desenvolvedores [09:26 Marcos; 09:40 Marcos].

**Cenários de uso**
1. `PRD-CEN-03` **Cadastro.** O cliente registra uma URL e escolhe quais status quer ouvir, por exemplo "só quero saber quando vira SHIPPED e DELIVERED" [09:31 Marcos; 09:33 Marcos]. Recebe uma chave secreta gerada pela plataforma para validar as mensagens.
2. `PRD-CEN-04` **Acompanhamento em tempo quase real.** Um pedido muda de status e o sistema do cliente é avisado em menos de 10 segundos, sem consulta periódica [09:02 Marcos].
3. `PRD-CEN-05` **Cliente temporariamente fora do ar.** A plataforma tenta de novo ao longo de cerca de 15 horas antes de desistir [09:17 Diego; Marcos].
4. `PRD-CEN-06` **Investigação de falha.** O cliente consulta as últimas 100 entregas, com sucesso ou falha, conteúdo, resposta e tempo de resposta [09:34 Marcos].
5. `PRD-CEN-07` **Troca de chave secreta.** O cliente pede uma nova secret e tem 24 horas para migrar os sistemas, com a antiga ainda válida [09:21 Sofia].
6. `PRD-CEN-08` **Reprocessamento.** Um administrador recoloca na fila uma notificação que esgotou as tentativas [09:18 Diego; 09:36 Sofia].

## 4. Objetivos e métricas de sucesso

| ID         | Objetivo                                                                        | Métrica                                                                                    | Meta                                                                               | Origem                                                                                                                                                                                       |
| ---------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PRD-OBJ-01 | Notificar o cliente com rapidez suficiente para ser percebido como "tempo real" | Tempo entre a mudança de status e o envio da notificação ao cliente                        | **Menos de 10 segundos** no caso normal                                            | [09:02 Marcos]                                                                                                                                                                               |
| PRD-OBJ-02 | Atender os três clientes que fizeram o pedido                                   | Clientes com webhook de pedidos em uso, sem depender de consulta periódica a `GET /orders` | **3 de 3** (Atlas, MaxDistribuição, Nova Cargo)                                    | **Derivada** de [09:00 Marcos]: a reunião não fixa essa meta; ela decorre do pedido formal dos três clientes                                                                                 |
| PRD-OBJ-03 | Entregar no prazo combinado com o cliente                                       | Feature disponível                                                                         | **Fim de novembro**, estimativa de **3 sprints**, incluindo a revisão de segurança | [09:45 Marcos; 09:46 Larissa]                                                                                                                                                                |
| PRD-OBJ-04 | Nunca perder uma mudança de status                                              | Mudanças de status sem notificação correspondente (para webhooks interessados)             | **Zero**                                                                           | **Derivada** de [09:40 Bruno: "Não pode ter caso de status mudar e evento não sair"]: a reunião não fixa um número; "zero" decorre da regra de que não pode haver status alterado sem evento |

A reunião não definiu metas de taxa de sucesso de entrega nem de adoção após o lançamento. Elas não foram inventadas aqui; podem ser definidas depois de medir o uso [09:37 Larissa: "depois que a gente medir o impacto"].

## 5. Escopo

### Incluso
- Cadastro, edição, remoção e listagem de webhooks por customer, com escolha dos status a receber [09:31–09:33].
- Notificação a cada mudança de status de pedido nos status escolhidos [09:33 Marcos].
- Assinatura das mensagens para o cliente verificar a origem e a integridade [09:19–09:22 Sofia].
- Tentativas automáticas de reenvio e guarda das notificações que falharam em definitivo [09:15–09:18].
- Consulta do histórico das últimas 100 entregas [09:34 Marcos].
- Reprocessamento manual por administradores, com registro de quem o fez [09:36 Sofia].
- Troca de secret com período de convivência de 24 horas [09:21 Sofia].

### Fora de escopo
Itens explicitamente descartados ou adiados na reunião:

| ID         | Item                                                          | Situação                                                          | Origem                                  |
| ---------- | ------------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------- |
| PRD-OOS-01 | Webhooks **de entrada** (clientes enviando para a plataforma) | Descartado                                                        | [09:02 Marcos]                          |
| PRD-OOS-02 | **E-mail** ao cliente quando o webhook falha repetidamente    | Fora desta fase; talvez em uma próxima, depois de medir o impacto | [09:37 Larissa; 09:38 Marcos: "futuro"] |
| PRD-OOS-03 | **Limite de taxa** de envio por cliente                       | Adiado: "observar e decidir depois"                               | [09:38 Diego; 09:39 Larissa]            |
| PRD-OOS-04 | **Dashboard visual** para o cliente                           | Fora; é projeto separado do time de frontend. Só endpoints        | [09:40 Larissa]                         |
| PRD-OOS-05 | **Arquivamento** de eventos entregues após cerca de 30 dias   | Fora desta feature                                                | [09:08 Diego]                           |
| PRD-OOS-06 | **Escala com vários workers** e ordenação global              | Problema futuro; hoje há ordenação apenas por pedido              | [09:13 Diego; Larissa]                  |
| PRD-OOS-07 | Garantia de entrega **exactly-once**                          | Rejeitada por complexidade                                        | [09:25 Diego]                           |

## 6. Requisitos funcionais

| ID        | Requisito                                                                                                                                                                                                                                                                                                                                       | Origem                                     |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| PRD-FR-01 | O cliente pode **cadastrar um webhook** informando URL e a lista de status que quer receber. A plataforma gera a secret e a devolve no cadastro.                                                                                                                                                                                                | [09:31 Marcos]                             |
| PRD-FR-02 | O cliente pode **editar** um webhook.                                                                                                                                                                                                                                                                                                           | [09:33 Bruno]                              |
| PRD-FR-03 | O cliente pode **remover** um webhook.                                                                                                                                                                                                                                                                                                          | [09:33 Bruno]                              |
| PRD-FR-04 | O cliente pode **listar** os webhooks de um customer.                                                                                                                                                                                                                                                                                           | [09:33 Bruno]                              |
| PRD-FR-05 | Cada webhook **escolhe os status** que quer ouvir, e só mudanças para esses status geram notificação.                                                                                                                                                                                                                                           | [09:33 Marcos; 09:34 Bruno]                |
| PRD-FR-06 | Toda **mudança de status** de pedido gera a notificação de mudança de status do pedido para os webhooks interessados, com os dados básicos do pedido, sem a lista de itens.                                                                                                                                                                     | [09:43 Diego]                              |
| PRD-FR-07 | A notificação é **assinada** (HMAC-SHA256) com uma secret **única por webhook**, para o cliente validar origem e integridade.                                                                                                                                                                                                                   | [09:20–09:22 Sofia]                        |
| PRD-FR-08 | O cliente pode **trocar a secret** pela API; a antiga continua válida por **24 horas**.                                                                                                                                                                                                                                                         | [09:21 Sofia; 09:22 Sofia]                 |
| PRD-FR-09 | Quando a entrega falha, a plataforma **tenta de novo** até 5 vezes após o envio inicial, com intervalos crescentes (1 min, 5 min, 30 min, 2 h, 12 h). **Leitura a confirmar:** a reunião diz "5 tentativas" e "total 5 tentativas"; a conta dos intervalos (cerca de 15 horas) leva a envio inicial mais 5 reenvios (ver Q11 do RFC e ADR-003). | [09:16–09:17; 09:48]                       |
| PRD-FR-10 | Esgotadas as tentativas, a notificação é **guardada** (com conteúdo, motivo e horário da falha) em vez de descartada.                                                                                                                                                                                                                           | [09:18 Diego]                              |
| PRD-FR-11 | Um **administrador** pode reprocessar uma notificação guardada; a plataforma registra **quem** fez. Perfis sem a role ADMIN não têm acesso.                                                                                                                                                                                                     | [09:18 Diego; 09:36 Sofia; Larissa]        |
| PRD-FR-12 | O cliente pode **consultar as últimas 100 entregas** de um webhook, com sucesso ou falha, conteúdo enviado, resposta e tempo de resposta.                                                                                                                                                                                                       | [09:34 Marcos]                             |
| PRD-FR-13 | Cada notificação tem um **identificador único de evento**, para o cliente identificar e ignorar repetições.                                                                                                                                                                                                                                     | [09:25 Diego]                              |
| PRD-FR-14 | A **mudança de status e o registro do evento são atômicos**: se o registro do evento falha, a mudança de status não acontece.                                                                                                                                                                                                                   | [09:40 Bruno; 09:41 Diego]                 |
| PRD-FR-15 | O cadastro de webhooks é feito por usuário autenticado de **qualquer role**; o identificador do cliente é informado na requisição e não vem do JWT.                                                                                                                                                                                             | [09:32 Larissa; 09:36 Marcos; 09:37 Sofia] |

## 7. Requisitos não funcionais

| ID         | Requisito                                                                                                                  | Origem                              |
| ---------- | -------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| PRD-NFR-01 | **Latência:** notificação entregue em menos de 10 segundos no caso normal. A espera de varredura de 2 segundos foi aceita. | [09:02 Marcos; 09:10 Larissa]       |
| PRD-NFR-02 | **Isolamento:** a lentidão ou queda do sistema de um cliente não pode afetar a mudança de status dos pedidos.              | [09:04 Bruno]                       |
| PRD-NFR-03 | **Segurança de transporte:** só URLs **HTTPS** são aceitas.                                                                | [09:23 Sofia]                       |
| PRD-NFR-04 | **Segurança das mensagens:** HMAC-SHA256 e secret por webhook; o vazamento de uma secret não compromete as outras.         | [09:21 Sofia]                       |
| PRD-NFR-05 | **Tamanho:** mensagens de até **64 KB**; acima disso é erro, não há truncamento.                                           | [09:23 Sofia; 09:24 Diego; Larissa] |
| PRD-NFR-06 | **Garantia de entrega:** *at-least-once*. O cliente pode receber a mesma notificação mais de uma vez e deve deduplicar.    | [09:24–09:26]                       |
| PRD-NFR-07 | **Ordenação:** garantida somente por pedido e com um único worker; não há ordenação global. Limitação conhecida.           | [09:12–09:14]                       |
| PRD-NFR-08 | **Tempo limite:** o cliente tem 10 segundos para responder a cada envio; passado esse tempo, conta como falha.             | [09:42 Diego]                       |
| PRD-NFR-09 | **Auditoria:** o reprocessamento de notificações registra quem o executou.                                                 | [09:36 Sofia]                       |
| PRD-NFR-10 | **Custo operacional:** sem infraestrutura nova além do banco de dados já em uso.                                           | [09:07 Larissa; Diego]              |
| PRD-NFR-11 | **Consistência com o produto:** a feature segue os padrões do sistema (módulos, erros, logs, validação).                   | [09:30 Larissa]                     |
| PRD-NFR-12 | **Revisão de segurança** antes do deploy, com pelo menos 2 dias úteis reservados.                                          | [09:46 Sofia]                       |

## 8. Decisões e trade-offs principais

| Decisão (em linguagem de produto)                                                                                          | Trade-off aceito                                                                                                           | ADR                                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| O evento é registrado junto com a mudança de status, e outro processo o envia depois                                       | Ganha consistência e isolamento; aceita uma espera de até 2 segundos                                                       | [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md), [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) `PRD-TRD-03` |
| Cinco reenvios ao longo de cerca de 15 horas (contagem a confirmar, ver PRD-FR-09), depois guarda e reprocessamento manual | Cobre quedas longas; um cliente fora do ar por mais tempo depende de ação do administrador                                 | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) `PRD-TRD-04`                                                              |
| Assinatura com secret própria por webhook e troca com 24h de convivência                                                   | Mais segurança; o cliente precisa implementar a verificação                                                                | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) `PRD-TRD-05`                                       |
| Entrega *at-least-once*                                                                                                    | Simples e padrão de mercado; repete notificações e transfere a deduplicação ao cliente, o que deve ser destacado no portal | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) `PRD-TRD-01`                                                 |
| Reuso dos padrões do projeto                                                                                               | Menos risco e menos prazo; sem tecnologias novas                                                                           | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) `PRD-TRD-06`                                                         |
| A notificação reflete o pedido no momento da mudança                                                                       | O conteúdo pode ficar defasado em relação ao estado atual do pedido, por desenho                                           | [ADR-007](adrs/ADR-007-payload-renderizado-na-insercao-da-outbox.md) `PRD-TRD-02`                                            |

## 9. Dependências

- `PRD-DEP-04` **Sistema de pedidos existente**: a notificação depende da mudança de status de pedido já implementada.
- `PRD-DEP-03` **Autenticação e perfis existentes** (JWT, roles ADMIN e OPERATOR) para proteger os endpoints.
- `PRD-DEP-05` **Banco de dados MySQL** já em uso; nenhuma infraestrutura nova [09:07].
- `PRD-DEP-01` **Equipe de Segurança (Sofia)**: revisão de segurança antes do deploy, com no mínimo 2 dias úteis, que deve ser agendada [09:46; 09:49 Sofia].
- `PRD-DEP-02` `PRD-DEP-08` **Produto (Marcos)**: documentação no portal de desenvolvedores, em especial sobre repetição de notificações e como validar a assinatura [09:26; 09:40]; e confirmação do prazo com a Atlas [09:47].
- `PRD-DEP-06` **Clientes B2B**: implementar o endpoint receptor com HTTPS, validar a assinatura e deduplicar por identificador de evento.
- `PRD-DEP-07` **Equipe de frontend**: dashboard visual é projeto separado e não bloqueia esta feature [09:40 Larissa].

## 10. Riscos e mitigação

Probabilidade e impacto abaixo são **avaliações de quem elabora o PRD**, não foram discutidos na reunião. Os fatos que as embasam estão referenciados.

| ID          | Risco                                                                                                                                                                                                                    | Probabilidade        | sdsdsd
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------- | ----------------------------------------------------- |
| PRD-RISK-01 | **Prazo:** 3 sprints para atender a data da Atlas, com revisão de segurança no fim [09:46–09:47]                                                                                                                         | Média                | Alto (a Atlas pode migrar para o concorrente [09:00]) | Escopo limitado ao fechado na reunião; revisão de segurança agendada com antecedência [09:49 Sofia]; Marcos confirma o prazo com a Atlas [09:47]. |
| PRD-RISK-02 | **Notificações repetidas** não tratadas pelo cliente: duplicam ações nos sistemas dele                                                                                                                                   | Média                | Médio                                                 | Identificador único por evento; documentação destacada no portal [09:26 Marcos].                                                                  |
| PRD-RISK-03 | **Ordem de chegada** diferente da ordem das mudanças em um mesmo pedido (retries, ou futura escala)                                                                                                                      | Baixa a média        | Médio                                                 | Limitação documentada [09:13 Larissa]; clientes só pediram saber se o pedido mudou, não ordenação global [09:14 Marcos].                          |
| PRD-RISK-04 | **Vazamento de secret** por um cliente (já ocorreu uma vez [09:22 Diego])                                                                                                                                                | Média                | Alto                                                  | Secret única por webhook, troca com 24h de convivência, revisão de segurança [09:21–09:22; 09:46].                                                |
| PRD-RISK-05 | **Rajadas de notificações** para um mesmo cliente, sem limite de taxa [09:38 Diego]                                                                                                                                      | Baixa                | Médio                                                 | Observar após o lançamento e decidir depois [09:39 Larissa].                                                                                      |
| PRD-RISK-06 | **Cliente fora do ar por mais de cerca de 15 horas**                                                                                                                                                                     | Baixa                | Médio                                                 | Notificações guardadas e reprocessamento manual por administrador [09:18; 09:36].                                                                 |
| PRD-RISK-07 | **Tabela de eventos crescendo** sem arquivamento                                                                                                                                                                         | Média, a longo prazo | Baixo a médio                                         | Arquivamento é tema de uma feature futura [09:08 Diego]; reavaliar depois do lançamento.                                                          |
| PRD-RISK-08 | **Cliente lento atrasa outros clientes:** o envio é feito em sequência, com limite de 10 segundos por cliente [09:42 Diego]; um cliente que não responde pode empurrar a notificação dos demais para além de 10 segundos | Baixa a média        | Médio                                                 | A meta de 10 segundos vale "no caso normal" [09:02 Marcos]. Opções técnicas em análise (FDD, risco FDD-RISK-10); a reunião não decidiu.           |

## 11. Critérios de aceitação

A feature está aceita quando:

1. `PRD-ACE-01` Um cliente consegue cadastrar, editar, listar e remover webhooks, escolhendo os status; a secret é devolvida no cadastro (PRD-FR-01 a 05).
2. `PRD-ACE-02` Uma mudança de status gera uma notificação para cada webhook interessado e nenhuma para os não interessados (PRD-FR-05, 06).
3. `PRD-ACE-03` A notificação chega ao cliente em menos de 10 segundos no caso normal (PRD-OBJ-01, PRD-NFR-01).
4. `PRD-ACE-04` O cliente consegue validar a assinatura com a secret do webhook, e, durante as 24h após a troca, com a secret antiga também (PRD-FR-07, 08).
5. `PRD-ACE-05` Uma falha na entrega gera novas tentativas nos intervalos definidos; esgotadas, a notificação fica guardada (PRD-FR-09, 10).
6. `PRD-ACE-06` Somente administradores reprocessam notificações guardadas, e o registro mostra quem o fez (PRD-FR-11).
7. `PRD-ACE-07` O cliente vê as últimas 100 entregas de um webhook (PRD-FR-12).
8. `PRD-ACE-08` Não existe mudança de status sem registro do evento, e a lentidão de um cliente não afeta a mudança de status de nenhum pedido (PRD-FR-14, PRD-NFR-02).
9. `PRD-ACE-09` URLs sem HTTPS e mensagens acima de 64 KB são recusadas (PRD-NFR-03, 05).
10. `PRD-ACE-10` A revisão de segurança foi concluída antes do deploy (PRD-NFR-12).

Os critérios técnicos detalhados estão no [FDD](FDD.md), seção "Critérios de aceite técnicos".

## 12. Estratégia de testes e validação

A reunião não definiu uma estratégia de testes formal. O que consta: testes ponta a ponta fazem parte da integração com o serviço de pedidos [09:46 Larissa]. A estratégia abaixo é uma **proposta** de quem elabora o PRD, alinhada ao que o projeto já faz (testes automatizados já presentes no repositório). `PRD-TST`

- **Testes automatizados de comportamento:** cada critério de aceitação acima vira ao menos um cenário, incluindo o caso de falha que desfaz a mudança de status e o de reenvio até a DLQ.
- **Testes ponta a ponta:** mudança de status de pedido até a chegada ao receptor simulado, medindo o tempo contra a meta de 10 segundos.
- **Testes de segurança:** assinatura válida e inválida, troca de secret e janela de 24 horas, acesso de role não ADMIN ao reprocessamento, URL não HTTPS. Revisão de código de segurança por Sofia antes do deploy [09:46].
- **Validação com os clientes:** Marcos atualiza os três clientes [09:49 Marcos] e acompanha a integração; as métricas de adoção e de taxa de sucesso, hoje sem meta, passam a ser definidas depois do lançamento.
- **Validação da duplicidade:** confirmar com os clientes que a deduplicação por identificador de evento está implementada do lado deles.
