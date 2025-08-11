# Análise de Desempenho - Jogadores do Brasileirão 2024 (Power BI)

*Status do Projeto: Concluído*

## 📖 Descrição
Este projeto consiste na criação de um dashboard interativo no Power BI para análise de estatísticas e desempenho dos jogadores do Campeonato Brasileiro de Futebol de 2024. O objetivo foi aplicar e demonstrar conhecimentos em todo o fluxo de um projeto de Business Intelligence, desde a coleta e tratamento dos dados (ETL) até a modelagem, criação de métricas (DAX) e visualização da informação.

O dashboard permite que o usuário filtre os dados por jogador, time e rodada, oferecendo uma visão detalhada e comparativa do desempenho em campo.

## 🚀 Funcionalidades
- **Visualização de KPIs principais:** Total de Gols, Total de Assistências, Média de Passes Completos (%) e Gols Esperados (xG).
- **Filtros interativos:** Análise dinâmica por Jogador, Time e Rodada.
- **Gráficos Detalhados:**
    - **Eficiência de Finalização:** Gráfico de dispersão que compara Gols marcados vs. Gols Esperados (xG).
    - **Participação em Gols:** Gráfico de barras com os jogadores que mais participaram de gols (Gols + Assistências).
    - **Desempenho ao Longo do Tempo:** Gráfico de linhas que acompanha a evolução de Gols e xG rodada a rodada.
- **Dica de Página (Tooltip):** Ao passar o mouse sobre um jogador, uma janela detalhada exibe suas principais estatísticas individuais.

## 🛠️ Ferramentas e Tecnologias Utilizadas
- **Power BI:** Ferramenta central para o desenvolvimento do projeto.
- **Power Query:** Utilizado para todo o processo de ETL (Extração, Transformação e Carga).
- **DAX (Data Analysis Expressions):** Linguagem usada para a criação de medidas e KPIs.
- **Kaggle:** Fonte dos datasets utilizados.

## 🔄 O Processo

#### 1. Coleta de Dados
Foram utilizados dois datasets do Kaggle:
- **Estatísticas dos Jogadores:** [Brasileiro Player Stats 2024](https://www.kaggle.com/datasets/eduardopalmieri/brasileiro-player-stats-2024)
- **Calendário de Jogos (para mapear rodadas):** [Campeonato Brasileiro de Futebol](https://www.kaggle.com/datasets/adaoduque/campeonato-brasileiro-de-futebol)

#### 2. ETL (Transformação e Limpeza com Power Query)
Esta foi a etapa mais desafiadora e crucial do projeto. O processo incluiu:
- **Modelagem Inicial:** A tabela original foi dividida em um **modelo estrela (Star Schema)**, contendo uma tabela fato (`f_Desempenho_Rodada`) e três tabelas dimensão (`d_jogador`, `d_time`, `d_Calendario`), otimizando a performance e a organização.
- **Limpeza de Dados:** Correção de tipos de dados, remoção de erros e valores nulos.
- **Resolução de Problemas:**
    1.  **Jogadores Homônimos:** Para evitar o agrupamento incorreto de estatísticas, foi criada uma chave única concatenando o nome do jogador com seu ID (`nome_unico`).
    2.  **Variação de Idade:** Para garantir a unicidade do jogador na tabela dimensão, a idade foi agregada utilizando o valor `Máximo`, representando a idade mais recente do atleta no campeonato.
    3.  **Mapeamento de Rodadas:** O maior desafio. Como os dados de desempenho continham apenas a data, foi necessário cruzar com a tabela de calendário de jogos. A solução envolveu uma **dupla mesclagem (merge)** no Power Query para identificar se o time era mandante ou visitante em determinada data, permitindo assim associar corretamente cada partida à sua respectiva rodada.

#### 3. Criação de Medidas com DAX
Foram criadas diversas medidas para enriquecer a análise, como:
- **Medidas Simples:** `Total de Gols`, `Total de Assistências`, etc.
- **Medidas de Performance:** `Participações em Gols (G+A)`, `Média de Passes Completos (%)`, `Gols por 90 Minutos`.
- **Medidas Avançadas:** `Total xG` (Gols Esperados), `Total xAG` (Assistências Esperadas) e os diferenciais `Desempenho de Finalização (G - xG)` e `Desempenho de Criação (A - xAG)`.

#### 4. Visualização e Dashboard
Com os dados tratados e as medidas prontas, o foco foi criar um dashboard limpo, objetivo e funcional. A escolha de cores, a disposição dos gráficos e o uso de funcionalidades como a dica de página foram pensados para facilitar a interpretação dos dados e gerar insights de forma rápida.

## 📷 Capturas de Tela

| Dashboard Final | Modelo de Relacionamento | Dica de Página (interação com card dos jogadores) |
|-----------------|--------------------------|---------------------------------------------------| 
| ![Dashboard](screenshots/dashboard_brasileiro2024.jpg) | ![Relacionamento](screenshots/relacionamento.jpg) | ![Tooltip](screenshots/page_tooltip.jpg)

## 🎯 Desafios e Aprendizados
O maior aprendizado deste projeto foi a constatação de que **a qualidade de um dashboard é diretamente dependente da qualidade do processo de ETL**. A resolução de problemas como a falta de uma chave para as rodadas exigiu um raciocínio lógico que conecta conhecimentos de diferentes ferramentas (similar a `JOINs` em SQL e `PROCV` em Excel) e reforçou a importância de um tratamento de dados robusto e criativo. Sem dados consistentes, a melhor visualização perde seu valor.

## 🚀 Como Utilizar
1. Faça o download do arquivo `.pbix`.
2. Abra o arquivo no Power BI Desktop.
3. Interaja com os filtros e explore os dados!

---
*Projeto desenvolvido por Fernando Miyazato como parte do portfólio de Análise de Dados.*