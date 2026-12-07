# ADR-002 — Worker em processo separado com polling de 2 segundos

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (quinta-feira, 09:00)

## Contexto

Os eventos gravados na outbox ([ADR-001](ADR-001-outbox-transacional-no-mysql.md)) precisam ser lidos e enviados por HTTP. O requisito dos clientes é entrega abaixo de 10 segundos. O projeto já tem uma entry-point para a API em `src/server.ts`, que registra tratamento de SIGINT e SIGTERM.

## Decisão

- O worker roda como **processo separado** da API, em uma nova entry-point `src/worker.ts`, com o script `npm run worker`. Se a API reiniciar, o worker não é perdido.
- O worker faz **polling a cada 2 segundos**: busca os eventos pendentes mais antigos, processa e marca. A latência mínima no pior caso é de 2 segundos, e isso foi aceito.
- Usa o mesmo banco e a mesma `DATABASE_URL`, mas com uma instância própria de `PrismaClient`, porque o cliente é por processo Node.
- A lógica de processamento fica no módulo de webhooks, em `webhook.worker.ts` ou `webhook.processor.ts`. A escolha entre os dois nomes não foi fechada na reunião.
- **Ordenação:** com um único worker, os eventos são processados por `created_at`, o que mantém a ordem por `order_id`. Não há garantia de ordenação global. Isso é uma **limitação conhecida e documentada**. Ao escalar para múltiplos workers a garantia se perde.

## Alternativas Consideradas

- **Trigger ou listener no banco.** Rejeitada. O MySQL não tem equivalente a NOTIFY/LISTEN do Postgres. Uma trigger só executa SQL e não avisa um processo externo. Avisar o worker exigiria improvisos, como escrever em arquivo ou chamar um endpoint.
- **Worker dentro do processo da API.** Rejeitada. Se a API reiniciar, o worker se perde.
- **Múltiplos workers em paralelo.** Fora do escopo desta feature. Futuras opções citadas: particionar por `order_id` ou usar lock pessimista.

## Consequências

### Positivas
- Isolamento: reinício da API não interrompe o envio.
- Segue o padrão de entry-point que já existe em `src/server.ts`.
- Polling simples atende o requisito de menos de 10 segundos.

### Negativas
- Latência mínima de até 2 segundos no pior caso.
- Há consultas periódicas ao banco mesmo sem eventos.
- Um novo processo precisa ser implantado e monitorado.
- Ordenação garantida apenas por `order_id` e apenas com um worker.
- Detalhes não definidos na reunião: tamanho exato do lote ("batch pequeno") e recuperação de uma linha em "processando" após queda do worker.

## Referências

- Transcrição: [09:09] Diego e Bruno, [09:10] Marcos e Larissa, [09:11] Diego, Larissa e Bruno, [09:12] Diego, [09:13] Diego e Larissa, [09:14] Marcos, [09:28] Bruno, [09:30] Bruno.
- Código: `src/server.ts`.
