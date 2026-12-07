================================================================================
PAINEL EXECUTIVO DE PERFORMANCE - BANCASSURANCE (OMNI1)
================================================================================

Este repositório/pasta contém a solução desenvolvida para o case técnico de
Analista de Inteligência e Performance. O projeto foi estruturado
com foco em boas práticas de Engenharia de Dados, Modelagem Dimensional
(Star Schema), DAX avançado e Data Storytelling, respeitando integralmente as
premissas estabelecidas (página única em 1920 x 1080 px utilizando apenas
recursos nativos do Power BI).

--------------------------------------------------------------------------------
1. ARQUITETURA E ENGENHARIA DE DADOS (INGESTÃO VIA GOOGLE DRIVE)
--------------------------------------------------------------------------------
Para garantir portabilidade, facilidade de compartilhamento e replicabilidade
sem dependência de caminhos locais (C:\...) que quebram quando o arquivo .pbix
é aberto em outra máquina, a ingestão de dados foi desenhada diretamente na
nuvem:

* Conexão Direta via Web (Web.Contents + Excel.Workbook):
  A planilha base (.xlsx) foi hospedada no Google Drive e conectada diretamente
  no Power Query por meio da URL de exportação/download direto:
  https://drive.google.com/uc?export=download&id=...
  Isso permite que qualquer avaliador ou membro da equipe atualize ou
  inspecione a fonte sem precisar reconfigurar diretórios locais.

* Tratamento e Tipagem (ETL no Power Query):
  - Padronização explícita de tipos de dados (datas, valores monetários,
    números inteiros e textos).
  - Limpeza e normalização de chaves de relacionamento para evitar registros
    órfãos ou falhas de integridade referencial.

* Modelagem Dimensional (Star Schema):
  - Tabelas Fato: Financiamentos (granularidade por contrato de financiamento
    realizado) e Assistências e Seguros (granularidade por produto
    comercializado dentro de um financiamento).
  - Tabelas Dimensão: Datas (tabela calendário contínua), Produtos (contendo os
    grupos de produto e taxas de comissão) e Agentes (cadastro e perfil dos
    parceiros).
  - Relacionamentos: Cardinalidade 1:N partindo das dimensões para as fatos com
    direção de filtro único, evitando ambiguidades e garantindo a integridade do
    contexto de filtro em cálculos cruzados entre bases.

--------------------------------------------------------------------------------
2. ARQUITETURA DAX E ORGANIZAÇÃO SEMÂNTICA
--------------------------------------------------------------------------------
Para manter o modelo escalável, limpo e de fácil manutenção para toda a equipe
da corretora, todas as métricas foram isoladas das tabelas físicas:

* Tabela Exclusiva de Medidas (Medidas):
  Criada diretamente via Power Query (utilizando tabela estruturada vazia com
  ocultação da coluna auxiliar), fazendo com que o Power BI a reconheça como
  repositório dedicado de métricas no topo da lista de campos.

* Organização em Subpastas (Display Folders):
  Dentro de _Medidas, as fórmulas foram categorizadas em subpastas temáticas
  , facilitando a localização rápida por qualquer
  analista ou usuário de negócio.

Principais Medidas Criadas:
* Prêmio Total:
  Soma total do valor de prêmio gerado pelas vendas de assistências e seguros.

* Comissão Total:
  Cálculo do montante repassado aos agentes parceiros com base nas regras e
  taxas de comissão vinculadas aos produtos vendidos.

* Receita Líquida:
  Diferença entre o Prêmio Total e a Comissão Total, entregando visão imediata
  de margem operacional pós-comissionamento.

* Ticket Médio:
  Razão entre o Prêmio Total e a quantidade de produtos vendidos (DIVIDE),
  medindo o valor médio por apólice/assistência emitida.

* Penetração por Grupo de Produto:
  Razão entre a quantidade de produtos vendidos de um determinado grupo e o
  volume total de financiamentos no contexto analisado
  (DIVIDE([Qtd Produtos], [Qtd Financiamentos])), isolando o contexto de
  produto no denominador para garantir precisão na comparação entre grupos.

* Variação Mensal da Penetração (MoM %):
  Medida de inteligência temporal (DATEADD / PREVIOUSMONTH) que compara a taxa
  de penetração do mês vigente contra o mês imediatamente anterior, exibindo a
  evolução percentual positiva ou negativa da conversão.

--------------------------------------------------------------------------------
3. DATA STORYTELLING E ESTRUTURA VISUAL (1920 x 1080 px)
--------------------------------------------------------------------------------
O layout foi projetado seguindo o padrão de leitura em "Z" e identidade visual
institucional da Omni1 (azul-marinho corporativo, laranja de destaque e tons
neutros para conforto visual), guiando o olhar do nível macro (executivo) para
o nível granular (operacional):

A. Cabeçalho e Controle Global (Topo)
   - Título e Subtítulo: Contextualização imediata do escopo (Acompanhamento
     Executivo de Performance - Financiamentos, Assistências e Seguros).
   - Segmentador de Período: Filtro deslizante e calendário
     (01/01/2023 - 31/12/2025) posicionado no canto superior direito para
     controle dinâmico de toda a página.

B. Bloco de KPIs Executivos (Superior Esquerdo)
   - Quatro cartões de alto contraste exibindo os pilares financeiros da
     operação: Prêmio Total, Comissão Total, Receita Líquida e Ticket Médio,
     permitindo diagnóstico instantâneo da saúde financeira e eficiência
     comercial.

C. Penetração por Grupo de Produto (Superior Central)
   - Gráfico de Colunas: Compara diretamente a taxa de conversão (cross-sell)
     entre os 5 grupos de produtos (Assistência Veicular, Garantia Mecânica,
     Assistência Residencial, Roubo e Furto e Prestamista), evidenciando onde
     está a maior aderência na ponta e onde existem oportunidades de expansão.
   - Ícone Informativo (i): Botão nativo com tooltip/orientação para apoiar a
     leitura da métrica de penetração pela equipe.

D. Acompanhamento Temporal e Variação MoM (Inferior Esquerdo)
   - Gráfico de Linhas: Apresenta a evolução mensal do Indicador de Penetração
     ao longo do tempo, combinando o valor absoluto da taxa no mês (rótulos
     superiores) com a medida de variação percentual em relação ao mês anterior
     (MoM %) na base do gráfico (com formatação condicional em verde para
     crescimento e vermelho para retração), facilitando a identificação de
     sazonalidades e impacto de campanhas comerciais.

E. Desempenho por Agente com Alternância de Indicadores (Direita)
   - Gráfico de Barras Horizontais Empilhadas/Comparativas: Exibe o ranking
     completo dos agentes parceiros (de José a Cecília), permitindo avaliar
     rapidamente os maiores ofensores e destaques de produção.
   - Interatividade Nativa via Indicadores (Bookmarks): Foram configurados 2
     botões/indicadores no canto superior do visual ("Qtd." e "Prêmio") que
     alternam dinamicamente a métrica exibida nas barras (comparativo de Qtd.
     Assistência e Seguros vs. Qtd. Financiamentos ou visão financeira de
     Prêmio), otimizando o espaço da página única sem poluir a tela.

--------------------------------------------------------------------------------
4. ROADMAP DE MELHORIAS E EVOLUÇÃO (ENGENHARIA, ORQUESTRAÇÃO E PRODUTO)
--------------------------------------------------------------------------------
Pensando na maturidade analítica da corretora e na transição deste painel para
um ecossistema corporativo escalável em produção, propõe-se o seguinte roadmap
de evolução:

4.1. Estruturação e Programação da Orquestração de Dados
* Pipelines Automatizados e Agendamento (Orchestration):
  Substituir extrações manuais ou baseadas em planilhas por rotinas programadas
  via Apache Airflow, Prefect, Azure Data Factory ou Microsoft Fabric Pipelines,
  estruturando DAGs com dependências explícitas (ingestão -> validação ->
  transformação -> atualização do modelo semântico via REST API do Power BI).
* Ingestão Orientada a Eventos e Retry Policies:
  Configurar políticas de reexecução automática (retries com exponential
  backoff), alertas de falha via Slack/Teams/e-mail e janelas de carga
  alinhadas ao fechamento diário das operações de crédito e emissão de
  apólices.

4.2. Arquitetura Medalhão e Engenharia de Dados (Bronze / Silver / Gold)
* Camada Bronze (Raw):
  Armazenamento imutável e particionado por data dos arquivos/eventos originais
  provenientes dos sistemas core de financiamento e seguradoras parceiras,
  garantindo rastreabilidade e reprocessamento histórico.
* Camada Silver (Trusted/Cleansed):
  Processamento via Python (Pandas/Polars/PySpark) ou dbt (data build tool)
  para deduplicação, padronização de chaves de negócio (ex.: vínculo explícito
  entre IdFinanciamento e IdVenda), tratamento de nulos e enriquecimento de
  regras de comissionamento.
* Camada Gold (Analytics/Serving):
  Disponibilização de tabelas fato e dimensão otimizadas em um Data Warehouse
  moderno (BigQuery, Snowflake, Databricks ou Fabric Warehouse), servindo como
  fonte única de verdade (Single Source of Truth) para o Power BI.

4.3. Governança, Qualidade de Dados (Data Quality) e Observabilidade
* Testes Automatizados de Qualidade:
  Implementação de contratos de dados e validações automáticas (via dbt tests
  ou Great Expectations) antes da publicação para o painel, bloqueando ou
  alertando anomalias como:
  - Vendas de produtos sem financiamento correspondente ou fora da janela
    temporal;
  - Produtos sem grupo definido ou com TaxaComissaoAgente nula/fora de faixa;
  - Quedas bruscas anômalas de volume diário que indiquem falha na integração
    com parceiros.
* Catálogo e Linhagem de Dados:
  Documentação centralizada de metadados, dicionário de KPIs e rastreamento
  ponta a ponta da origem de cada coluna até os visuais executivos.

4.4. Escalabilidade de Performance e Evolução Analítica no Power BI
* Atualização Incremental e Particionamento:
  Configuração de Incremental Refresh nas tabelas fato (Financiamentos e
  Assistências e Seguros) no Power BI Service, processando apenas os últimos
  dias/meses móveis e preservando o histórico consolidado.
* Segurança em Nível de Linha (RLS - Row-Level Security):
  Implementação de regras dinâmicas de RLS para que cada agente ou gestor
  regional visualize automaticamente apenas a sua carteira quando o painel for
  distribuído em escala para toda a rede comercial.
* Modelagem Preditiva e Propensão a Cross-Sell:
  Incorporação de scores estatísticos/ML na camada Gold para identificar
  perfis de financiamento (segmento do veículo, idade da frota, perfil do
  agente) com maior propensão de conversão por grupo de produto, transformando
  o painel de descritivo em prescritivo.