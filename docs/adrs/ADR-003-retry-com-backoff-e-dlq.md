# ADR-003 — Retry com backoff exponencial e DLQ em tabela separada

- **Status:** Aceito, com a contagem de tentativas sujeita a confirmação (ver Decisão e Q11 do [RFC](../RFC.md))
- **Data:** reunião técnica de webhooks (quinta-feira, 09:00)

## Contexto

Clientes podem ficar indisponíveis. Houve cliente com indisponibilidade de duas horas em manutenção planejada. É preciso decidir quantas vezes e com que intervalos reenviar, e o que fazer com eventos que não puderam ser entregues.

## Decisão

- **Retry com backoff exponencial, 5 tentativas de reenvio**, com intervalos de **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas**. A soma dos intervalos é de 14h36m, os "quase 15 horas" entre a primeira falha e a última tentativa [09:17 Diego].
- **Leitura adotada de "5 tentativas":** o envio inicial mais 5 reenvios, um para cada intervalo da progressão (6 envios no total). É a única leitura que fecha com os intervalos e com o total citados na reunião: com 5 envios no total haveria só 4 intervalos (2h36m). A reunião diz apenas "5 tentativas" e não explicita essa distinção; ela é uma interpretação, detalhada no [FDD](../FDD.md) (seção 4.3). Se os revisores entenderem que são 5 envios no total, os intervalos e o total mudam e este ADR deve ser revisado.
- Após esgotar os reenvios (falha do 5º reenvio), a falha é permanente e o evento vai para uma **DLQ em tabela separada**, `webhook_dead_letter`, com o payload, o motivo da falha e o timestamp.
- O reprocessamento é **manual**, por `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente.
- O replay exige role **ADMIN**, reaproveitando o `requireRole` que já existe em `src/middlewares/auth.middleware.ts`, e **registra em log quem executou o replay**, para auditoria.
- O timeout de cada chamada HTTP do worker é de 10 segundos; estourar o timeout conta como falha e agenda retry.

## Alternativas Consideradas

- **Retry indefinido com backoff.** Rejeitada: o evento ficaria pendurado para sempre se o cliente sumisse.
- **3 tentativas.** Rejeitada: seria pouco. Uma indisponibilidade de manhã mataria o evento em cerca de 30 minutos.
- **Marcar como "failed" na própria outbox.** Rejeitada em favor da tabela separada, que deixa a leitura da outbox principal mais limpa e serve de evidência para debug e reprocessamento.
- **Reprocessamento automático.** Não adotado: a decisão foi replay manual por endpoint admin.
- **Aviso por e-mail ao cliente após falhas repetidas.** Fora do escopo desta fase; talvez em uma próxima fase.

## Consequências

### Positivas
- Cobre indisponibilidades longas sem reter eventos para sempre.
- A outbox fica enxuta, e a DLQ preserva o contexto da falha.
- O replay manual é auditável, pois exige ADMIN e registra o autor.

### Negativas
- Um cliente fora do ar por mais de cerca de 15 horas perde a entrega automática e depende de replay manual.
- Aumenta o número de tabelas e de endpoints a manter.
- Não definidos na reunião: jitter, e a fórmula de cálculo dos intervalos além da lista fixa. A contagem de "5 tentativas" (com ou sem o envio inicial) é interpretação, conforme descrito na Decisão.
- Na reunião, a janela foi descrita como "12 ou 24 horas" em [09:15] e como "quase 15 horas" em [09:17]. Esta decisão adota a progressão de [09:17].

## Referências

- Transcrição: [09:14] Larissa, [09:15] Diego e Bruno, [09:16] Diego, [09:17] Diego, Marcos e Larissa, [09:18] Diego e Bruno, [09:35] Diego, [09:36] Sofia e Larissa, [09:42] Diego, [09:37] Larissa (e-mail fora de escopo).
- Código: `src/middlewares/auth.middleware.ts` (`requireRole`).
