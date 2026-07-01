# codex-knowledge-classifier

Projeto base para uma skill do Codex que classifica posts, artigos e outras fontes em notas Markdown duráveis com pontuação de confiabilidade.

## Objetivo

Começar simples: skill + Markdown estruturado. O Obsidian continua como base operacional; SQLite, CLI e MCP entram apenas quando houver dor real de escala.

## Estrutura

- `skills/classify-knowledge-source/SKILL.md`: fluxo principal da skill.
- `skills/classify-knowledge-source/references/rubric.md`: rubrica de confiabilidade 1-5.
- `skills/classify-knowledge-source/references/obsidian-note-template.md`: template de nota para vaults Obsidian.

## Caminho recomendado

1. Usar a skill para classificar fontes manualmente assistidas pelo Codex.
2. Salvar notas Markdown no vault seguindo convenções locais.
3. Após volume suficiente, criar um CLI para validar frontmatter, detectar duplicatas e gerar relatórios.
4. Considerar MCP apenas se múltiplos clientes precisarem consultar ou registrar fontes como ferramenta.

## Critério de pronto da fase 1

- A skill é descoberta pelo Codex.
- Uma URL pode virar nota Markdown com score, motivo, resumo, aplicabilidade e riscos.
- Duplicidade por URL é checada antes de persistir.
- O usuário consegue discutir ou revisar a classificação antes de salvar.
