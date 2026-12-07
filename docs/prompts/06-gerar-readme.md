# Prompt 06 — README do processo

**Etapa:** 6 de 6 (ADRs → RFC → FDD → PRD → Tracker → README)
**Saída esperada:** `README.md` na raiz, substituindo o enunciado original.
**Entradas:** o histórico real desta sessão, `git log`, `docs/prompts/` e os documentos entregues.

## Prompt

```text
Você é o autor do pacote de design docs e vai documentar o PROCESSO de produção no README.md da raiz,
em português, substituindo o enunciado. O enunciado original continua acessível pelo histórico do git.

ESTRUTURA OBRIGATÓRIA
1. Sobre o desafio (1 a 2 parágrafos, em palavras próprias)
2. Ferramentas de IA utilizadas (com o papel de cada uma)
3. Workflow adotado (ordem de produção e organização da interação com a IA)
4. Prompts customizados (pelo menos 2, em blocos de código)
5. Iterações e ajustes (pelo menos 2 momentos concretos em que a IA errou ou foi superficial, o que foi
   corrigido, e quantas iterações principais houve)
6. Como navegar a entrega (caminhos dos arquivos e ordem sugerida de leitura)

REGRAS
- Relate somente o que de fato aconteceu: use git log, os arquivos de docs/prompts/ e o que foi
  corrigido. Não invente ferramentas, iterações nem números.
- Os prompts mostrados devem ser os que foram realmente usados (copie de docs/prompts/).
- Cite apenas arquivos que existem no repositório.
- Seja honesto sobre o que ficou como proposta ou em aberto nos documentos.
- Não altere nada além de README.md e docs/prompts/06-gerar-readme.md.
```

## Critérios de verificação da etapa

Marcados com base na auditoria de `docs/REVISAO.md` (2ª auditoria, commit `96367d7`; evidências e verificações por script na seção 6 do relatório).

- [x] As 6 seções obrigatórias presentes.
- [x] Pelo menos 1 ferramenta de IA listada.
- [x] Pelo menos 2 prompts em blocos de código, iguais aos de `docs/prompts/`.
- [x] Pelo menos 2 iterações concretas e reais.
- [x] Todo caminho citado existe.
