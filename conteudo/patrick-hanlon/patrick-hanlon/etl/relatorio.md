---
id: "patrick-hanlon-relatorio-etl"
type: "review"
status: "active"
area: "sistema"
created: "2026-11-11"
updated: "2026-11-11"
sensitivity: "internal"
sources:
  - "**B003**"
  - "**B016**"
  - "**B017**"
  - "**B018**"
  - "**W001**"
  - "**W003**"
  - "**W004**"
  - "**W005**"
  - "**W007**"
  - "**W009**"
  - "**W012**"
  - "**W013**"
  - "**W014**"
  - "**W015**"
  - "**W016**"
  - "**W017**"
  - "**W018**"
  - "**W019**"
  - "**W020**"
  - "**W021**"
  - "**W022**"
confidence: "high"
review_after: null
---
# Relatório do ETL

## Processo

- EXTRAÇÃO pesquisou livros, PDFs, artigos, entrevistas e transcrições públicas. As capturas integrais ficaram em diretórios temporários.
- TRANSFORMAÇÃO produziu Q&As curtos com IDs, temas, nível de conhecimento, confiança, fontes e localizadores.
- CARGA gerou fichas compactas, notas temáticas e a consulta lexical local. As capturas brutas não foram copiadas ao vault.

## Contagens

- Registries de entrada: 39 linhas; 38 URLs canônicas após aliases.
- Q&As finais: 39 em 13 temas.
- Acesso por URL canônica: blocked: 2, full_text: 28, metadata_only: 6, partial: 2.
- Com texto capturado: 30 registros. Isso não significa texto de livro.
- Registros de livros: 4 full_text, 1 partial, 6 metadata_only e 1 blocked.
- Não foi localizado PDF oficial integral dos dois livros.

## Pesquisa

- Agent Reach Exa: 47 consultas; 244 entradas de resultados retornadas; 155 entradas solicitadas; 4 erros.
- Resultados retornados não equivalem a fontes únicas, fontes lidas ou trechos incorporados.
- Os logs completos de pesquisa ficam no diretório temporário de auditoria.

## Cobertura de livros

Primal Branding e The Social Code foram identificados, mas nenhum texto integral oficial foi encontrado. A página institucional, os decks, os catálogos e o artigo parcialmente extraído foram classificados por seu tipo real. Consulte **bibliografia** e **limites de cobertura**.

## Integridade e orçamento

- Cada ficha registra dois hashes separados: hash do corpo Markdown da ficha e hash do artefato de captura. Os escopos estão nos campos hash_scope e capture_hash_scope.
- O hash do artefato de captura não autentica a página remota. Registros bloqueados podem conter somente resposta de bloqueio.
- A transformação limita a alocação de resposta a 170 palavras por fonte, com evidência breve de até 25 palavras e nota de até 5 palavras.
- Transformação finalizada em 2026-11-11 (America/Recife).

## Arquivos de auditoria temporários

Os registries e logs do ETL permanecem em /tmp/patrick-hanlon-etl-20261111. Eles não são dependências da consulta no vault.
