---
id: "patrick-hanlon-cobertura"
type: "review"
status: "active"
area: "sistema"
created: "2026-11-11"
updated: "2026-11-11"
sensitivity: "internal"
sources:
  - "**B001**"
  - "**B002**"
  - "**B003**"
  - "**B005**"
  - "**B016**"
  - "**B017**"
  - "**B018**"
confidence: "high"
review_after: null
---
# Cobertura e limites

## Inventário canônico

- 38 URLs canônicas, após excluir 1 alias(s) de duplicatas explícitas.
- Texto acessível em 30 registros: 28 full_text e 2 partial.
- Somente metadados: 6 registros.
- Bloqueados: 2 registros.
- 39 Q&As finais, distribuídos por tema.

Os estados de acesso referem-se à captura da página. Eles não são cobertura do livro.

## Livros

- Foram confirmados dois títulos: **Primal Branding** e **The Social Code**.
- Não foi encontrado PDF oficial integral de nenhum dos dois títulos.
- A prévia Google Books de **B005** contém sumário, índice e páginas selecionadas. Ela não representa capítulos completos.
- **B003** é a página institucional de Thinktopia. Sua leitura integral não é leitura do livro.
- **B016** e **B017** são apresentações textuais. Elas não são capítulos nem PDFs integrais dos livros.
- **B018** é um artigo integral que declara conter um excerto parcial de The Social Code.

## Registros repetidos e limites de captura

- W006 aponta para B018 na mesma URL e hash; foi excluído da contagem canônica.
- **B002** documenta divergência de metadados regionais do mesmo ISBN de **B001**; não é confirmação independente do conteúdo.
- Hashes de captura validam bytes dos artefatos locais, não autenticidade remota nem licença de reprodução.
- Registros bloqueados podem conter somente uma resposta de bloqueio, não o conteúdo da fonte.
- Capturas completas, transcrições brutas e páginas integrais permanecem em diretório temporário fora do vault.
- A busca lexical não prova ausência em temas sem resultado.
