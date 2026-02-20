# Datastream e Replicação Contínua de Dados

O **Datastream** permite a replicação contínua de bancos de dados relacionais on-premises ou multi-cloud, como:

- Oracle  
- MySQL  
- PostgreSQL  
- SQL Server  

para o Google Cloud.

O Datastream oferece opções de *Change Data Capture (CDC)* para backfill histórico ou permite propagar apenas novas mudanças, com os dados sendo armazenados no Cloud Storage ou no BigQuery para análises.

Você tem flexibilidade nas opções de conectividade e pode replicar dados seletivamente nos níveis de:

- Schema  
- Tabela  
- Coluna  

O Datastream possibilita replicação de dados em tempo real a partir dos sistemas de origem para diversos casos de uso.

Ele suporta:

- Replicação direta para o BigQuery para analytics  
- Processamento customizado no Dataflow antes do carregamento no BigQuery  
- Arquiteturas orientadas a eventos  

Além disso, o Datastream pode ser usado com templates do Dataflow para tarefas contínuas de replicação e migração de bancos de dados, tornando-se uma ferramenta versátil para integração de dados no Google Cloud.

## Captura de mudanças (CDC)

O Datastream acessa o *write-ahead log (WAL)* do banco de dados de origem para capturar e processar alterações que serão propagadas downstream.

Ele suporta os mecanismos de log específicos de cada banco:

- LogMiner (Oracle)  
- Binary Log (MySQL)  
- Logical Decoding (PostgreSQL)  
- Transaction Logs (SQL Server)  

Esses eventos de mudança, como inserções, atualizações e exclusões, são processados pelo Datastream e transformados em formatos estruturados como:

- Avro  
- JSON  

prontos para armazenamento no Google Cloud, normalmente em tabelas do BigQuery, permitindo replicação quase em tempo real para analytics e outros casos de uso.

## Estrutura das mensagens do Datastream

As mensagens de eventos do Datastream contêm duas seções principais:

- **Metadados genéricos**  
- **Payload**

### Metadados

Fornecem contexto sobre os dados, como:

- Tabela de origem  
- Timestamps  
- Informações relacionadas  

### Payload

Contém as alterações reais dos dados em formato chave-valor, refletindo os nomes das colunas e seus respectivos valores.

Essa estrutura permite replicação eficiente e organizada, além do rastreamento das mudanças.

Além disso, as mensagens também incluem metadados específicos da fonte, como:

- Nome do banco de dados  
- Schema  
- Tabela  
- Tipo de alteração (por exemplo, INSERT)  
- Identificadores específicos do sistema  

Essas informações adicionais ajudam a rastrear a linhagem dos dados (*data lineage*) e entender o contexto das mudanças replicadas.

## Padronização de tipos de dados

O Datastream simplifica a replicação usando tipos de dados unificados para mapear diferentes bancos de origem e destino.

Por exemplo:

- Oracle (number)  
- MySQL (decimal)  
- PostgreSQL (numeric)  
- SQL Server (decimal)  

Todos são representados de forma consistente como **decimal** durante a replicação.

Quando os dados chegam ao Google Cloud, podem ser transformados novamente conforme o destino:

- Avro → decimal  
- JSON → number  
- BigQuery → numeric  

Isso garante consistência e compatibilidade de tipos entre diferentes sistemas de banco de dados, simplificando todo o processo de replicação.

## Resumo das opções de migração

Em resumo, o Google Cloud oferece várias opções para migração e replicação de dados:

- `gcloud storage` — adequado para transferências online menores  
- **Storage Transfer Service** — lida eficientemente com transferências online maiores  
- **Transfer Appliance** — ideal para migrações offline massivas  
- **Datastream** — fornece replicação contínua online de dados estruturados, suportando velocidades batch e streaming  

Escolha a opção que melhor se adapta ao tamanho dos seus dados, tipo de transferência e requisitos de disponibilidade.
