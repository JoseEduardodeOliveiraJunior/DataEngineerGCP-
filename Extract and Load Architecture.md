# Padrão de Pipeline: Extract and Load (EL)

O padrão de pipeline **Extract and Load (EL)** concentra-se nas ferramentas e opções para trazer dados diretamente para o BigQuery, eliminando a necessidade de transformação antecipada.

O Extract and Load simplifica significativamente a ingestão de dados no BigQuery.

Esse padrão utiliza ferramentas como:

- `bq load`  
- Data Transfer Service  

para carregar dados diretamente de diversas fontes ou utiliza **external tables** e **BigLake tables** para tornar os dados acessíveis via BigQuery.

Esse padrão também oferece recursos de agendamento e elimina a necessidade de cópia de dados, promovendo maior eficiência nos pipelines.

## Flexibilidade do BigQuery no tratamento de dados

O BigQuery oferece ampla flexibilidade no manuseio de dados.

Ele suporta carregamento a partir de vários formatos, incluindo:

- Avro  
- Parquet  
- ORC  
- CSV  
- JSON  
- Exportações do Firestore  

Da mesma forma, você pode exportar artefatos do BigQuery, incluindo resultados de consultas e dados de tabelas, para formatos como:

- CSV  
- JSON  
- Avro  
- Parquet  

Isso facilita a integração com outras ferramentas e sistemas.

## Formas de carregar dados no BigQuery

O BigQuery oferece duas maneiras principais de carregar dados:

### 1. Interface gráfica (UI)

A interface do Console facilita o processo, permitindo:

- Selecionar arquivos  
- Definir formatos  
- Detectar automaticamente o schema  

### 2. Comando SQL `LOAD DATA`

O `LOAD DATA` oferece mais controle, sendo ideal para:

- Automação  
- Acrescentar dados (*append*)  
- Substituir tabelas existentes (*overwrite*)  

Esse método é amplamente usado em pipelines de produção.
