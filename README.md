# Focos de fogo ativo no Brasil em 2025

MVP da pós-graduação em Ciência de Dados e Analytics da PUC-Rio, na disciplina de Análise de Dados e Boas Práticas.

**Autor** — Eric Pontes da Luz

## Objetivo

Analisar a distribuição mensal dos focos de fogo ativo detectados no Brasil em 2025 e comparar a participação dos biomas no mês de maior ocorrência.

1. Quais foram os três meses com mais focos e qual percentual do total anual eles representaram juntos?
2. Qual bioma concentrou mais focos no mês de pico e qual foi sua participação no total nacional daquele mês?

## Dados

A base contém 136.393 registros de janeiro a dezembro de 2025. Cada linha representa uma detecção de foco de fogo ativo pelo satélite de referência do Programa Queimadas do INPE. O notebook verifica o preenchimento e a duplicidade dos registros, converte a coluna de data e resume as contagens por mês e por bioma. [Fonte original do INPE](https://dataserver-coids.inpe.br/queimadas/queimadas/focos/csv/anual/Brasil_sat_ref/)

| Arquivo | Conteúdo |
|---|---|
| [MVP_Queimadas_Final_Revisado.ipynb](MVP_Queimadas_Final_Revisado.ipynb) | Notebook com diagnóstico, análise exploratória, pré-processamento, gráficos e conclusão. |
| [focos_br_ref_2025.zip](focos_br_ref_2025.zip) | Arquivo anual com os registros usados na análise. |

## Como executar

1. Abra o arquivo `MVP_Queimadas_Final_Revisado.ipynb` no Google Colab.
2. Na seção 3, confira se a variável `url` aponta para o link **Raw** de `focos_br_ref_2025.zip` neste repositório.
3. Execute as células em ordem, do início ao fim. O Pandas lê o CSV diretamente do ZIP. O notebook usa Python, Pandas e Matplotlib e informa as versões na seção 3.

## Principais resultados

- **H1.** Setembro, outubro e novembro somaram **78.193 detecções**, o equivalente a **57,33%** do total de 2025. Outubro teve a maior contagem mensal, com **28.678 focos**.
- **H2.** O Cerrado concentrou **11.856 detecções** em outubro, o equivalente a **41,34%** do total nacional do mês.

Os resultados descrevem as detecções por satélite em 2025. Comparar a extensão da área queimada exigiria dados de área, e identificar padrões que se repetem ao longo do tempo exigiria a análise de outros anos.
