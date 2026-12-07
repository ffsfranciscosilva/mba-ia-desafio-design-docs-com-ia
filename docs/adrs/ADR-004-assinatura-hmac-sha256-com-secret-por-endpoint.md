# ADR-004 — Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period

- **Status:** Aceito
- **Data:** reunião técnica de webhooks (quinta-feira, 09:00)

## Contexto

Os eventos carregam dados de pedidos e são enviados para endpoints fora da infraestrutura da empresa. O cliente precisa validar que a requisição veio da plataforma e que o payload não foi adulterado. Já houve um cliente que vazou uma secret em log de aplicação.

## Decisão

- O corpo da requisição é assinado com **HMAC-SHA256**, e a assinatura vai no header `X-Signature`. O cliente verifica do lado dele.
- Cada endpoint de webhook tem uma **secret única**. Não existe secret global da plataforma, para que o vazamento de uma não comprometa as demais.
- A secret é gerada pelo sistema e devolvida na criação do webhook.
- A secret é **rotacionável pela API**. Ao rotacionar, a secret antiga continua válida por **24 horas** em paralelo (grace period) e depois deixa de valer.
- A configuração do webhook armazena URL, secret, `customer_id` e estado ativo.

Este ADR cobre a escolha do mecanismo de assinatura. Como `X-Timestamp`, `X-Webhook-Id` e os demais headers são montados fica para o FDD. HTTPS obrigatório (validação no schema Zod) é um requisito, não decisão arquitetural.

## Alternativas Consideradas

- **Secret global da plataforma.** Rejeitada: se vaza uma, vazam todas.
- **Secret sem rotação.** Rejeitada: a rotação foi exigida como parte da decisão.
- **Rotação com corte imediato da secret antiga.** Rejeitada: o cliente precisa de tempo para migrar os sistemas, daí o grace period de 24 horas.
- **Sem assinatura.** Não atenderia o requisito de autenticidade e integridade.

## Consequências

### Positivas
- HMAC-SHA256 é o padrão de mercado, e todo cliente sério já tem biblioteca para isso.
- O vazamento de uma secret afeta um único endpoint.
- A rotação permite migração sem indisponibilidade.

### Negativas
- Durante o grace period o sistema precisa manter duas secrets válidas para o mesmo endpoint.
- Não definidos na reunião: o formato exato do valor de `X-Signature` (por exemplo, prefixo), se o timestamp entra no conteúdo assinado, como a secret é armazenada em repouso e como a assinatura se comporta durante o grace period (se é enviada uma ou duas vezes).
- A geração de secret e o HMAC exigem revisão de segurança antes do deploy, com pelo menos dois dias úteis reservados para a Sofia.

## Referências

- Transcrição: [09:19] Sofia, [09:20] Sofia e Bruno, [09:21] Sofia e Bruno, [09:22] Diego e Sofia, [09:23] Sofia, [09:31] Marcos, [09:44] Diego e Sofia, [09:46] Sofia.
- Código: `src/modules/` (o novo módulo de webhooks segue o padrão dos módulos existentes; ver [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)).
