# Utilizando o comando `bq` no BigQuery

O comando **`bq`** do Google Cloud SDK oferece uma forma programática de interagir com o BigQuery.

Com ele, você pode criar objetos do BigQuery, como datasets e tabelas, usando comandos no estilo Linux, como:

- `bq mk`

O comando **`bq load`** permite carregar dados de forma eficiente para tabelas do BigQuery.

## Parâmetros importantes do `bq load`

Alguns parâmetros principais do `bq load` incluem:

- Definir o formato da fonte (por exemplo, CSV)  
- Ignorar linhas de cabeçalho  
- Especificar o dataset e a tabela de destino  

Você também pode carregar dados de vários arquivos no Cloud Storage usando *wildcards*.

Além disso, é possível fornecer opcionalmente um arquivo de schema para definir a estrutura da tabela.

Essas opções oferecem flexibilidade e controle para carregar dados no BigQuery a partir de diversas fontes.
