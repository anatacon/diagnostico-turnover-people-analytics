# Diagnóstico de Turnover e Retenção de Talentos — TechSolutions Corp

### Contexto e Desafio de Negócio
No mercado corporativo atual, a perda constante de talentos chave (Turnover) gera custos altíssimos de rescisão, novos recrutamentos e queda na produtividade. Este projeto simula um diagnóstico de People Analytics de ponta a ponta para identificar os principais fatores de desgaste dos colaboradores e subsidiar decisões estratégicas da alta liderança com base em dados, eliminando o "achismo" na gestão de pessoas.

---

### Objetivos do Projeto
1. **Mapear** o cenário macro de rotatividade (Turnover) por departamento.
2. **Investigar** hipóteses comportamentais e financeiras causadoras de pedidos de desligamento voluntário.
3. **Modelar** um banco de dados relacional (Star Schema) no SQL para integrar dados cadastrais e de engajamento.
4. **Gerar** subsídios limpos para a criação de um painel estratégico e interativo de gestão em Power BI.

---

### Tecnologias Utilizadas
* **Python (Pandas, NumPy, Seaborn & Matplotlib):** Engenharia de dados, tratamento de dados nulos (saneamento do time de Suporte), análise exploratória de dados (EDA) e visualizações estatísticas avançadas (Boxplots e Subplots proporcionais).
* **SQL (SQLite):** Modelagem de dados relacional (Star Schema) dividida em tabelas Dimensão e Fato dentro do banco corporativo `db_techsolutions_hr.db`.
* **Power BI & DAX:** Construção de dashboard executivo, dinâmico e modelagem de indicadores chave (KPIs) de recursos humanos.

---

### Principais Insights Extraídos (Data Insights)
* **O Gatilho da Sobrecarga:** Descobriu-se que a remuneração média de quem sai é praticamente idêntica à de quem fica. O verdadeiro problema está nas **Horas Extras**. Colaboradores que não fazem hora extra têm um turnover saudável de **8.69%**. Já entre os que realizam horas extras, o turnover salta para **68.09%**.
* **Fatores Irrelevantes para a Demissão:** Através de análises de distribuição (Boxplots), foi provado estatisticamente que a faixa etária e a faixa salarial não diferem entre os colaboradores que saem e os que permanecem. O fator decisivo é o descontentamento geral (a satisfação despenca de uma média de 3.71 para 2.00) provocado estritamente pelo esgotamento.
* **Setores Críticos:** Os departamentos de Vendas (32.9%) e Tecnologia (28.8%) registram os piores índices de retenção, diretamente correlacionados com a sobrecarga de trabalho e realização crônica de horas extras.

---

### Estrutura Física de Pastas (Repositório)

O projeto foi estruturado utilizando as melhores práticas de organização de diretórios para garantir escalabilidade e fácil manutenção:

* **diagnostico-turnover-people-analytics/**
    * **📂 notebooks/**
        * `analise_turnover_e_modelagem.ipynb` *(Jupyter Notebook com engenharia de dados, gráficos e queries SQL)*
    * **📂 data/**
        * `db_techsolutions_hr.db` *(Banco de dados relacional SQLite oficial da TechSolutions)*
        * `dados_rh_brutos.csv` *(Base bruta original com inconsistências simuladas)*
        * `dim_colaboradores.csv` *(Tabela dimensão tratada e exportada)*
        * `fato_engajamento.csv` *(Tabela fato tratada e exportada)*
    * **📂 dashboards/**
        * `dashboard_people_analytics.pbix` *(Painel executivo e interativo do Power BI)*

---

### Como Executar o Projeto

1. **Reprodutibilidade dos Dados:** Abra o Jupyter Notebook localizado em `notebooks/analise_turnover_e_modelagem.ipynb` e execute todas as células. O script irá limpar as inconsistências de dados, criar o banco de dados SQLite local na pasta `data/` e exportar as tabelas dimensão e fato em formato CSV.
2. **Atualização do Dashboard:** Ao abrir o arquivo `dashboard_people_analytics.pbix` no Power BI Desktop, mude o caminho da fonte de dados no Power Query para apontar para a sua pasta local `data/` e clique em **Atualizar (Refresh)** para recalcular todos os visuais com os dados finais.