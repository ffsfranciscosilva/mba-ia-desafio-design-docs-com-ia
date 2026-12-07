# Prompt 05 — Tracker

**Etapa:** 5 de 6 (ADRs → RFC → FDD → PRD → Tracker → README)
**Saída esperada:** `docs/TRACKER.md`.
**Entradas:** `TRANSCRICAO.md`, `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md`, `docs/adrs/` e o código existente (somente leitura).

## Prompt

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

## Critérios de verificação da etapa

- [x] Tabela no formato obrigatório, com as 6 colunas.
- [x] Todo par `[hh:mm] Nome` conferido contra `TRANSCRICAO.md` por script (timestamp e falante).
- [x] Todo caminho `CODIGO` conferido contra o repositório por script.
- [x] Pelo menos 70% `TRANSCRICAO` e pelo menos 5 `CODIGO`.
- [x] Propostas rotuladas como "Proposta", não como decisão.
- [x] Cobertura de 80% dos itens: na primeira versão, medida em cerca de 65% pela auditoria de revisão; após a correção, conferida por script que compara as unidades enumeráveis de PRD, RFC e FDD (linhas de tabela e listas numeradas) com as linhas do Tracker.
