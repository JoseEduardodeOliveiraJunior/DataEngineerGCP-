# Acesso a Dados Externos no BigQuery e BigLake

As capacidades de acesso a dados do BigQuery vão além do seu próprio armazenamento.

O BigQuery permite consultar dados que residem em fontes como:

- Cloud Storage  
- Google Sheets  
- Bigtable  

por meio de **tabelas externas**.

Além disso, as **tabelas BigLake** possibilitam consultar dados armazenados no Cloud Storage e até em outros provedores de armazenamento em nuvem, expandindo o alcance e a flexibilidade do BigQuery para análises.

---

## Opções para Análise de Dados Estruturados

O BigQuery oferece diferentes abordagens:

### 🔹 Tabelas nativas do BigQuery

- Dados são carregados diretamente no BigQuery  
- Alto desempenho para analytics  
- Envolve movimentação de dados  

### 🔹 Tabelas externas

- Permitem consultar dados diretamente no Cloud Storage sem carregá-los no BigQuery  
- Indicadas para acessos menos frequentes  
- Podem ter limitações como:
  - Performance inferior  
  - Sem estimativa de custo  
  - Sem preview de tabela  
  - Sem cache de consultas  

Também é possível consultar dados do **Google Sheets** diretamente no BigQuery, informando a URL da planilha e o formato, tratando a planilha como uma tabela.

---

## BigLake: o melhor dos dois mundos

As **tabelas BigLake** combinam:

- Alto desempenho de analytics  
- Dados permanecem no Cloud Storage  
- Nenhuma movimentação ou cópia de dados  

Com BigLake, você pode usar SQL padrão do BigQuery (`SELECT`, `JOIN`, etc.) para consultar dados externos como se estivessem em tabelas nativas.

Por trás dos bastidores, o BigLake utiliza:

- Apache Arrow para manipulação eficiente de dados  
- Cache de metadados para melhorar performance  
- Segurança refinada  

---

## Cache de Metadados do BigLake

O BigLake mantém um cache com informações sobre os dados externos, como:

- Tamanho dos arquivos  
- Contagem de linhas  
- Estatísticas de colunas (mínimo e máximo)  
- Metadados de arquivos Parquet no Cloud Storage  

Esse cache permite:

- Evitar listar todos os objetos  
- Filtrar arquivos e partições mais rapidamente  
- Aplicar *dynamic predicate pushdown*  
- Melhorar significativamente a performance das consultas  

O cache também pode ser usado pelo Spark via conector Spark–BigQuery.

A atualização do cache é configurável, variando de:

- 30 minutos  
- até 7 dias  

Podendo ser atualizada automaticamente ou manualmente.

---

## Gerenciamento de Permissões

### Tabelas externas

- Exigem permissões separadas:
  - Na tabela  
  - Na fonte de dados subjacente  

Isso pode tornar o gerenciamento de acesso mais complexo.

### Tabelas BigLake

- Utilizam uma service account para delegar acesso  
- Desacoplam o acesso à tabela do acesso à fonte de dados  
- Simplificam permissões e aumentam a segurança  

---

## Resumo

Tanto tabelas externas quanto BigLake permitem consultar dados fora do BigQuery, mas o BigLake oferece recursos mais avançados:

### ✅ BigLake

- Suporta múltiplos formatos e localizações (inclusive multi-cloud)  
- Melhor performance  
- Cache de metadados  
- Segurança em nível de linha e coluna  
- Ideal para cenários corporativos de data lake  

### ⚠️ Tabelas externas

- Mais simples de configurar  
- Menos recursos de segurança  
- Performance limitada  

👉 Em ambientes enterprise e data lakes modernos, **BigLake é a opção mais poderosa, flexível e segura**.
