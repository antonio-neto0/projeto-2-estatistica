#  Análise Estatística de Abordagens Policiais e Condições Climáticas (2005–2015)

Projeto desenvolvido para a disciplina de **Estatística Aplicada à Computação** do curso de **Engenharia da Computação** no **IFPB**. O objetivo do trabalho é realizar a limpeza, manipulação de séries temporais, análise exploratória e cruzamento relacional entre o dataset de abordagens de trânsito da polícia de Rhode Island (`police.csv`) e registros meteorológicos históricos (`weather.csv`) entre os anos de **2005 e 2015**.

---

##  Etapas Desenvolvidas no Projeto

O notebook está estruturado em **4 Tarefas principais**:

### 1. Limpeza e Preparação dos Dados (`police.csv`)
* **Inspeção Inicial:** Carregamento da base original contendo **91.741 registros** e **15 variáveis**.
* **Remoção de Colunas Irrelevantes:** Exclusão das variáveis `county_name` (100% nula) e `state` (valor constante).
* **Tratamento de Dados Ausentes:** Remoção de registros sem identificação de gênero (`driver_gender`), resultando em uma base limpa de **86.536 abordagens**.
* **Ajuste de Tipagem:** Conversão das colunas `is_arrested` para booleano (`bool`) e `district` para categórico (`category`).
* **Indexação Temporal:** Fusão de `stop_date` e `stop_time` em um objeto `datetime` (`stop_datetime`) definido como índice do DataFrame para análises temporais.

### 2. Análise de Infrações por Gênero e Resultado
* **Frequência de Infrações:** Contagem das violações mais comuns, destacando o excesso de velocidade (`Speeding`) como a infração predominante e a falta de cinto de segurança (`Seat belt`) como a menos recorrente.
* **Tabelas de Contingência (`pd.crosstab`):** Cruzamento de frequência absoluta e relativa entre gênero (`M` / `F`), tipo de infração (`violation`) e desfecho da abordagem (`stop_outcome`).
* **Taxa de Revistas (`search_conducted`):** Agrupamento por gênero e tipo de infração para avaliar a disparidade na realização de buscas veiculares.

### 3. Análise Temporal (Horas e Anos) e Distritos Policiais
* **Taxa de Prisões por Hora:** Cálculo da probabilidade de prisão ao longo das 24 horas do dia e visualização em gráfico de linhas.
* **Evolução Anual (2005–2015):** Reamostragem temporal (`resample('YE')`) comparando a taxa anual de apreensão de drogas (`drugs_related_stop`) com a taxa de revistas realizadas.
* **Comparação entre Distritos:** Análise comparativa das infrações registradas nas zonas policiais (`Zone K1`, `Zone K2`, `Zone K3`).

### 4. Cruzamento com Dados Meteorológicos (`weather.csv`)
* **Análise de Temperatura:** Avaliação estatística (`describe()`) e visualização em *Boxplot* de `TMIN`, `TAVG` e `TMAX`, além da criação da amplitude térmica diária (`TDIFF`) visualizada em histograma.
* **Classificação Climática (`rating`):** Soma das 20 variáveis de eventos climáticos extremos (`WT01` a `WT22`) e discretização (`pd.cut`) dos dias em três categorias: `good`, `bad` e `worse`.
* **Junção de Datasets (`pd.merge`):** Integração dos dados de trânsito com a classificação climática diária para investigar o impacto do clima no comportamento dos motoristas e nas decisões policiais.

---

##  Principais Resultados e Insights

* **Incidência de Infrações:** O excesso de velocidade (`Speeding`) lidera as ocorrências (**48.423 casos**), enquanto a falta de cinto de segurança (`Seat belt`) é a menor (**2.856 casos**).
* **Equidade nas Multas por Velocidade:** Homens (**94,46%**) e mulheres (**95,22%**) recebem multas (`Citation`) em proporções praticamente idênticas quando parados por excesso de velocidade.
* **Disparidade nas Revistas:** Motoristas do sexo masculino passam por revistas veiculares em **4,54%** das abordagens — mais que o dobro da taxa registrada para motoristas do sexo feminino (**1,92%**).
* **Correlação entre Revistas e Drogas:** A série histórica de 2005 a 2015 refutou a hipótese de correlação positiva direta: enquanto a taxa de revistas caiu ao longo dos anos (de **4,92%** para **2,85%**), a taxa de ocorrências envolvendo drogas apresentou tendência de alta (de **0,65%** para **1,23%**).
* **Impacto do Clima:** O tipo de infração e o desfecho das paradas mantêm um padrão estável independentemente do clima. Contudo, as infrações por falta de cinto de segurança caem drasticamente conforme o clima piora (**4,55%** em dias bons vs. **0,06%** em dias severos), indicando maior cautela preventiva dos motoristas sob condições adversas.

---

##  Tecnologias Utilizadas

* **Linguagem:** Python 3
* **Ambiente:** Jupyter Notebook
* **Bibliotecas:**
  * `Pandas` (limpeza, tabelas cruzadas, agrupamentos, reamostragem temporal e junção de datasets)
  * `NumPy` (operações numéricas)
  * `Matplotlib` (gráficos de barras, linhas, boxplots e histogramas)

---

##  Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone https://github.com/antonio-neto0/projeto-2-estatistica.git
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd projeto-2-estatistica
   ```
3. Certifique-se de que os datasets `police.csv` e `weather.csv` estejam na mesma pasta do notebook.
4. Instale as dependências necessárias:
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
5. Inicie o Jupyter Notebook e execute as células:
   ```bash
   jupyter notebook
   ```

---

## Autor

Desenvolvido por **Antonio João da Silva Neto**  
Estudante de Engenharia da Computação — IFPB  
[LinkedIn](https://www.linkedin.com/in/antonio-neto0/) | [GitHub](hhttps://github.com/antonio-neto0)
