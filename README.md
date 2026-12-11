# 🌾 Crop Analysis — Análise Preditiva e Dashboard da Produção Agrícola na Índia

## 📌 Visão Geral do Projeto
A agricultura é um dos pilares centrais da economia da Índia, respondendo por cerca de 16% do PIB nacional e empregando mais de 45% da força de trabalho do país. Diante desse cenário, este projeto tem como objetivo analisar padrões históricos da produção agrícola indiana entre os anos de **2010 e 2017**, identificar anomalias nos registros, treinar modelos de **Machine Learning** para previsão de safras e estimar a receita bruta gerada pela venda das culturas.

Os resultados e simulações são consolidados em um dashboard interativo desenvolvido em **Streamlit**, permitindo a exploração de dados por estado, distrito, ano e cultura agrícola.

---

## 🎯 Objetivos
* **Tratamento e Saneamento de Dados:** Identificar e corrigir inconsistências na base histórica, incluindo valores ausentes (`NaN`), colunas excedentes sem padronização e erros de digitação nos nomes dos distritos indianos (cruzando com a base oficial de distritos).
* **Análise Exploratória de Dados (EDA):** Mapear tendências temporais, dispersão geográfica e correlações entre área plantada (`Area`), produtividade (`Yield`) e volume produzido (`Production`).
* **Modelagem Preditiva (Machine Learning):** Avaliar e otimizar algoritmos de regressão (*Linear Regression*, *Ridge*, *Lasso*, *ElasticNet*, *Decision Tree* e *Random Forest*) para prever o volume de produção agrícola e calcular o faturamento bruto estimado com base no preço por quilograma de cada cultura.
* **Visualização Interativa:** Disponibilizar um painel de controle dinâmico em Streamlit com gráficos interativos em Plotly para suporte à tomada de decisão.

---

## 🗂️ Estrutura dos Dados
A base de dados (`Data.xlsx`) está organizada em três abas principais:
* **`Crops_data`**: Histórico anual (2010–2017) por estado e distrito indiano contendo área cultivada (`1000 ha`), produção (`1000 tons`) e rendimento (`Kg per ha`) para diversas culturas agrícolas (como Arroz, Trigo, Cevada, Algodão, Cana-de-açúcar, Soja, entre outras).
* **`Prices per kg`**: Tabela de referência financeira com o preço estimado por quilograma (`R$`) para cada uma das 29 culturas catalogadas.
* **`Districts`**: Lista oficial dos 311 distritos utilizada como gabarito para padronização e correção ortográfica dos registros (ex.: *Kadapa YSR*, *Gurdaspur*, *Ludhiana*, *Mandi* e *Koraput*).

---

## ⚙️ Tecnologias e Bibliotecas Utilizadas
* **Linguagem:** Python 3.10+
* **Manipulação e Análise de Dados:** `pandas`, `numpy`, `openpyxl`
* **Machine Learning:** `scikit-learn` (Regressão Linear, Regularização, Árvores de Decisão, Random Forest e `GridSearchCV`)
* **Visualização de Dados:** `plotly`, `matplotlib`
* **Aplicação Web / Dashboard:** `streamlit`

---

## 🚀 Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/crop-analysis.git](https://github.com/seu-usuario/crop-analysis.git)
   cd crop-analysis
   ```

2. **Crie e ative um ambiente virtual:**
   ```bash
   python -m venv venv
   # No Linux/macOS:
   source venv/bin/activate
   # No Windows:
   venv\Scripts\activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Execute o dashboard Streamlit:**
   ```bash
   streamlit run app.py
   ```
   *(Caso deseje explorar o pipeline de limpeza, EDA e testes de modelos, abra os notebooks na pasta do projeto via Jupyter ou Google Colab).*

---

## 👨‍💻 Autor
* **Lucas C. L. Pimentel** — *Responsável pelo Projeto*
