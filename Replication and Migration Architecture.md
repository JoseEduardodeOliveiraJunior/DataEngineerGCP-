# Replicação e Migração de Dados no Google Cloud

A etapa de replicação e migração de um pipeline de dados concentra-se nas ferramentas e opções para trazer dados de sistemas internos ou externos para o Google Cloud, para posterior refinamento.

O Google Cloud fornece um conjunto abrangente de ferramentas para migrar e replicar seus dados.

Você pode começar a replicação e migração usando ferramentas como:

- Comando `gcloud storage`  
- Transfer Appliance  
- Storage Transfer Service  
- Datastream  

Depois disso, você pode transformar os dados conforme necessário antes de finalmente armazená-los no Google Cloud.

Os dados podem se originar de ambientes *on-premises* ou multi-cloud, incluindo:

- Sistemas de arquivos  
- Object stores  
- HDFS  
- Bancos de dados relacionais  

O Google Cloud oferece opções para:

- Transferências pontuais (*one-off*)  
- Replicações agendadas  
- Captura de mudanças nos dados (*Change Data Capture — CDC*)  

Os dados geralmente são armazenados em Cloud Storage ou BigQuery.

O Google Cloud também fornece migração adicional de workloads com opções para vários tipos de bancos de dados.

Utilize o **Database Migration Service** para transições contínuas a partir de:

- Oracle  
- MySQL  
- PostgreSQL  
- SQL Server  

Para outros formatos de dados ou migrações mais complexas, utilize ferramentas ETL como o **Dataflow**, que oferece uma ampla variedade de templates capazes de lidar com bancos NoSQL ou não relacionais.

O destino final pode ser:

- Cloud SQL  
- AlloyDB  
- BigQuery  

dependendo das suas necessidades.

## Impacto do tamanho dos dados e da rede

A facilidade de migrar dados depende fortemente do tamanho dos dados e da largura de banda da rede.

Por exemplo:

- Com **1 TB de dados**, uma rede de **100 Gbps** leva cerca de **2 minutos** para transferir.  
- O mesmo volume em uma rede de **100 Mbps** leva aproximadamente **30 horas**.

O comando `gcloud storage` ou o **Storage Transfer Service** são adequados para conjuntos de dados menores.

Para volumes maiores, considere o **Transfer Appliance** para transferências offline mais rápidas.
