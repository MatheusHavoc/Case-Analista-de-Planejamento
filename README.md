# Case Analista de Planejamento

Case analitico voltado a planejamento, tratamento de dados e construcao de indicadores de negocio. O notebook trabalha uma base em Excel, cria tabelas auxiliares, trata colunas e explora resultados com visualizacoes.

## Objetivo

Transformar uma base operacional em uma visao analitica para apoiar acompanhamento de performance e tomada de decisao em planejamento.

## O que o projeto demonstra

- Leitura de arquivo Excel com Pandas.
- Remocao de colunas sem valor analitico.
- Criacao de tabelas auxiliares para analise.
- Tratamento e entendimento detalhado das colunas.
- Analise de qualidade dos dados.
- Visualizacoes com Plotly.
- Organizacao por secoes de carregamento, tratamento, resultados e EDA.

## Stack

- Python
- Pandas e NumPy
- Plotly
- Jupyter Notebook / Google Colab

## Arquivos

| Arquivo | Descricao |
| --- | --- |
| `Case_Planejamento.ipynb` | Notebook principal com tratamento e analise do case. |

## Como executar

1. Abra o notebook no Google Colab ou Jupyter.
2. Disponibilize o arquivo Excel usado no case no caminho esperado ou ajuste a celula de leitura.
3. Execute as celulas em ordem.

## Pontos fortes para portfólio

O projeto tem aderencia a contextos reais de BI e planejamento. Para Engenharia de Dados Júnior, ele demonstra transformacao de planilhas em visoes analiticas, um cenario comum em migracoes para pipelines mais robustos.

## Limitações atuais

- O arquivo de entrada nao esta versionado nem documentado.
- O notebook depende de caminho do Google Drive.
- Nao ha dicionario de dados nem definicao formal de metricas.
- A etapa de transformacao ainda nao foi separada em funcoes ou scripts.
- Falta uma conclusao executiva mais objetiva.

## Próximas melhorias recomendadas

- Documentar schema, origem e granularidade do Excel.
- Criar funcoes reutilizaveis para limpeza e calculo de indicadores.
- Adicionar validacoes de qualidade para campos obrigatorios.
- Criar uma versao SQL das principais tabelas auxiliares.
- Produzir uma camada final de indicadores com nomes e regras de negocio.
