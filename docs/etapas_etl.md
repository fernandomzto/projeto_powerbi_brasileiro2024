# Etapas do ETL - Projeto Power BI Campeonato Brasileiro 2024

Este documento descreve, de forma técnica e detalhada, as etapas de **Extração**, **Transformação** e **Carga** (ETL) realizadas no projeto de análise de jogadores do Campeonato Brasileiro 2024.

---

## 1. Extração de Dados

### Fontes Utilizadas
- **[database_players.csv]**  
  Dataset principal com estatísticas dos jogadores, incluindo:
  - Nome
  - Idade
  - Posição
  - Time
  - Nacionalidade
  - Métricas de desempenho: Gols, Assistências, Finalizações, Cartões, xG, etc.

- **[database_brasileiro_full.csv]**  
  Dataset com informações de:
  - Data da partida
  - Rodada
  - Time mandante
  - Time visitante

- **[Mapeamento_Jogos.xlsx]**  
  Arquivo auxiliar criado para mapear a correspondência entre:
  - Data
  - Time
  - Adversário
  - Número da rodada

---

## 2. Transformação de Dados (Power Query)

### 2.1 Padronização Inicial
- Alteração dos tipos de dados corretos em cada coluna.
- Remoção de linhas em branco e registros inválidos.
- Renomeação de colunas para nomenclatura uniforme.

---

### 2.2 Estruturação do Modelo
- Criação da **tabela fato** `f_Desempenho_Rodada` contendo:
  - Estatísticas numéricas e variáveis que mudam ao longo do campeonato.
  - Chaves de ligação (`id_jogador`, `id_time`, `data`).
- Criação das **tabelas dimensão**:
  - `d_Jogador` — informações fixas de cada jogador.
  - `d_Time` — nomes e identificadores dos times.
  - `d_Data` — calendário com datas e metadados.

---

### 2.3 Solução para Problemas Específicos
1. **Jogadores com nomes iguais**
   - Criação de coluna personalizada concatenando `nome + id_jogador` para garantir unicidade.

2. **Variação da idade durante o campeonato**
   - Agrupamento de registros do mesmo jogador usando:
     - Nome
     - Nacionalidade
   - Cálculo da idade máxima (`Max`) para considerar a mais recente.

3. **Datas sem relação direta com rodadas**
   - Integração com dataset auxiliar (`database_brasileiro_full.csv`).
   - Padronização dos nomes dos times para permitir mesclagem.
   - Lógica de junção condicional para identificar adversários:
     - Se `Time` = `Mandante` → adversário = `Visitante`
     - Se `Time` = `Visitante` → adversário = `Mandante`
   - Combinação dos resultados em colunas únicas de **Adversário** e **Rodada**.

---

### 2.4 Técnicas Utilizadas
- **Mesclagens** (joins) condicionais no Power Query.
- **Colunas personalizadas** com expressões `if/else`.
- **Agrupamentos** com operações de agregação.
- **Remoção e substituição de valores** para padronização de nomenclaturas.

---

## 3. Carga (Load)

- Dados carregados para o Power BI Desktop.
- Relacionamentos definidos em modelo **Star Schema**.
- Garantia de integridade referencial por meio de chaves primárias/estrangeiras.

---

## 4. Considerações

O processo de ETL foi a parte mais trabalhosa do projeto e demonstrou que:
- Dados brutos raramente chegam prontos para análise.
- É essencial ter atenção na padronização e no tratamento para evitar resultados distorcidos.
- Conhecimentos de **SQL** (JOINs), **Excel** (PROCV, SE) e **lógica condicional** foram fundamentais para resolver problemas no Power Query.

---

## 5. Arquivos Referenciados

- `../dados/database_players.csv`
- `../dados/database_brasileiro_full.csv`
- `../dados/Mapeamento_Jogos.xlsx`
