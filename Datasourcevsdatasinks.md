# Etapas de Ingestão, Transformação e Armazenamento no Pipeline de Dados

## Ingestão (Ingest)

A etapa de ingestão de um pipeline de dados é o ponto em que os dados se tornam uma fonte de dados e passam a ficar disponíveis para uso nas etapas seguintes.

Pense em uma fonte de dados como o ponto inicial da jornada dos seus dados.

São dados brutos, não processados, aguardando para serem transformados em insights valiosos.

Qualquer sistema, aplicação ou plataforma que cria, armazena ou compartilha dados pode ser considerada uma fonte de dados.

Dois exemplos de produtos do Google Cloud usados na fase de ingestão são:

- **Cloud Storage** — um data lake que armazena diversos tipos de fontes de dados  
- **Pub/Sub** — um sistema de mensagens assíncronas que entrega dados de sistemas externos  

## Transformação (Transform)

A etapa de transformação de um pipeline de dados representa as ações realizadas sobre uma fonte de dados para ajustar, modificar, unir ou personalizar os dados, de modo que atendam a requisitos específicos de consumo ou relatórios.

Existem três principais padrões de transformação:

- Extract and Load (EL)  
- Extract, Load, and Transform (ELT)  
- Extract, Transform, and Load (ETL)  

Você explorará cada um desses padrões em módulos próprios mais adiante no curso.

## Armazenamento (Store)

A etapa de armazenamento de um pipeline de dados representa o último passo, quando os dados são depositados em sua forma final.

Um *data sink* é o destino final da jornada dos dados.

É onde os dados processados e transformados são armazenados para uso futuro, análise e tomada de decisões.

Pense nisso como o reservatório no fim do rio, onde informações valiosas são coletadas e ficam prontamente disponíveis.

Dois exemplos de produtos do Google Cloud usados na fase de armazenamento são:

- **BigQuery** — um data warehouse serverless  
- **Bigtable** — um banco de dados NoSQL altamente escalável  
