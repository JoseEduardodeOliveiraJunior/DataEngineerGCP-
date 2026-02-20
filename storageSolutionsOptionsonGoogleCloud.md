    # Principais Produtos do Google Cloud para Engenharia de Dados

Existem vários produtos importantes no Google Cloud utilizados por engenheiros de dados.

## Cloud Storage

Um dos principais produtos é o **Cloud Storage**.

Dados não estruturados geralmente são mais adequados para serem armazenados no Cloud Storage.

Dentro do Cloud Storage, os objetos são acessados usando requisições HTTP, incluindo *ranged GETs* para recuperar partes dos dados.

A única chave é o nome do objeto.

Existe metadado do objeto, mas o próprio objeto é tratado como bytes não estruturados.

A escala do sistema permite servir grandes conteúdos estáticos e aceitar uploads de usuários, incluindo vídeos, fotos e arquivos.

Cada objeto pode ter até **cinco terabytes**.

O Cloud Storage é construído para alta disponibilidade, durabilidade, escalabilidade e consistência.

É uma solução ideal para hospedar sites estáticos e armazenar imagens, vídeos, objetos, blobs e qualquer dado não estruturado.

### Classes de armazenamento

O Cloud Storage possui quatro classes principais:

- Standard Storage  
- Nearline Storage  
- Coldline Storage  
- Archive Storage  

Essas classes se diferenciam pelo período esperado de acesso aos objetos.

## Bancos de dados no Google Cloud

Você tem uma ampla gama de serviços de armazenamento com bom custo-benefício para dados estruturados ao desenvolver no Google Cloud.

Não existe uma solução única para todos os casos — a escolha do armazenamento e do banco de dados depende da sua aplicação e da carga de trabalho.

Algumas opções incluem:

- **Cloud SQL** — serviço gerenciado de banco de dados relacional  
- **AlloyDB** — banco PostgreSQL totalmente gerenciado e de alta performance  
- **Spanner** — banco relacional totalmente gerenciado que oferece forte consistência e escalabilidade horizontal  
- **Firestore** — banco de dados NoSQL de documentos, serverless, rápido e com escalabilidade automática  
- **BigQuery** — data warehouse corporativo, serverless, totalmente gerenciado para analytics  
- **Bigtable** — banco NoSQL de alta performance  

O Bigtable é projetado para buscas rápidas por chave-valor e suporta latência consistente abaixo de 10 milissegundos.

## Data Lake e Data Warehouse

Dois conceitos fundamentais em engenharia de dados são **data lake** e **data warehouse**.

### Data Lake

Um data lake é um grande repositório para armazenar dados brutos e não processados em vários formatos, incluindo:

- Não estruturados  
- Semi-estruturados  
- Estruturados  

Ele serve como armazenamento centralizado para diferentes tipos de dados, permitindo casos de uso flexíveis como ciência de dados, aplicações e tomada de decisões de negócio.

### Data Warehouse

Um data warehouse é um repositório estruturado projetado para armazenar dados pré-processados e agregados de múltiplas fontes.

É usado principalmente para análises de negócio de longo prazo, permitindo consultas e relatórios eficientes para decisões bem informadas.

Data warehouses geralmente operam como sistemas independentes, separados de outras soluções de armazenamento.

## BigQuery

O **BigQuery** é um data warehouse corporativo serverless totalmente gerenciado para análises.

Ele possui recursos integrados como:

- Machine Learning  
- Análise geoespacial  
- Business Intelligence  

O BigQuery consegue escanear terabytes em segundos e petabytes em minutos.

É uma excelente solução para workloads de **OLAP (Online Analytical Processing)** voltados à exploração e processamento de grandes volumes de dados.

Também é muito adequado para relatórios com ferramentas de BI.

### Acesso aos dados no BigQuery

O BigQuery oferece várias formas simples de acessar os dados:

1. Editor SQL no Console do Google Cloud  
2. Ferramenta de linha de comando `bq`, parte do Google Cloud SDK  
3. API REST robusta, com suporte a sete linguagens de programação  

### Organização e permissões

O BigQuery organiza tabelas em unidades chamadas **datasets**.

Esses datasets pertencem ao seu projeto do Google Cloud.

Ao referenciar uma tabela em consultas SQL ou via código, você usa o formato:

