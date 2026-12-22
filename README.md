# Visualização de Dados com Python 📊

Repositório dedicado à resolução de exercícios, projetos práticos e avaliações de **Visualização de Dados com Python**, abrangendo desde gráficos fundamentais e análise de distribuições até visualizações interativas, mapas geoespaciais e diagnóstico de modelos.

## 📁 Estrutura do Projeto

```text
data-visualization/
├── visualization_1/
│   ├── 01_tipos_de_variaveis.md
│   ├── 02_frequencias.ipynb
│   ├── 03_variavel_ordinal.ipynb
│   ├── 04_exploratoria_vs_comunicacao.ipynb
│   ├── 05_escalas_e_representacoes_enganosas.ipynb
│   ├── 06_figure_axes_pyplot.ipynb
│   ├── 07_serie_temporal_anotacoes.ipynb
│   ├── 08_barras_agrupadas_empilhadas.ipynb
│   ├── 09_subplot_vs_subplots.ipynb
│   ├── 10_projeto_integrado_visualizacao.ipynb
│   └── 11_desafio_antes_e_depois.ipynb
├── visualization_2/
│   ├── 01_flight_delays_hist.ipynb
│   ├── 02_flight_delays_ecdf.ipynb
│   ├── 03_flight_delays_kde.ipynb
│   ├── 04_airlines_boxplot.ipynb
│   ├── 05_outliers_iqr.ipynb
│   ├── 06_tips_distributions.ipynb
│   ├── 07_penguins_analysis.ipynb
│   ├── 08_diamonds_log_scale.ipynb
│   ├── 09_market_returns.ipynb
│   ├── 10_integrated_view.ipynb
│   └── 11_challenge_misleading_charts.ipynb
├── visualization_3/
│   ├── conjunto_vinho.ipynb
│   ├── pairplot.ipynb
│   ├── regressao.ipynb
│   └── scatterplots.ipynb
├── visualization_4/
│   └── 1_exercicios_visualizacao_dados_plotnine.ipynb
├── visualization_5/
│   ├── outputs/
│   ├── 01_plotly_gapminder.ipynb
│   └── 02_folium_paraiba.ipynb
├── visualization_6/
│   ├── outputs/
│   ├── folium_01_terremotos_usgs.ipynb
│   ├── folium_02_densidade_pe_ibge.ipynb
│   ├── folium_03_atlas_mundial_wb.ipynb
│   ├── folium_04_citibike_nyc.ipynb
│   └── folium_05_clima_mundial_openmeteo.ipynb
├── visualization_7/
│   ├── av1_01_escolha_grafico_eixo_truncado.ipynb
│   ├── av1_02_matplotlib_figure_axes.ipynb
│   ├── av1_03_distribuicoes_outliers_iqr.ipynb
│   ├── av1_04_seaborn_palmer_penguins.ipynb
│   └── av1_05_grammar_of_graphics_plotly.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## 📚 Conteúdo por Módulo

* **`visualization_1/`**: Fundamentos de visualização de dados, tipos de variáveis, frequências, variáveis ordinais, análise exploratória vs. comunicação, escalas e representações enganosas, `Figure`/`Axes`/`pyplot`, séries temporais com anotações, barras agrupadas/empilhadas e projeto integrado.
* **`visualization_2/`**: Distribuições e estatística descritiva — histogramas, ECDF, KDE, boxplots, identificação de outliers via IQR, escalas logarítmicas e gráficos enganosos.
* **`visualization_3/`**: Análise exploratória com Seaborn — gráficos de dispersão (`scatterplots`), regressão, `pairplot` e estudo do conjunto de vinhos.
* **`visualization_4/`**: Exercícios de visualização com a Gramática dos Gráficos (`plotnine`).
* **`visualization_5/`**: Visualização interativa com Plotly (Gapminder) e mapeamento geoespacial com Folium (Paraíba).
* **`visualization_6/`**: Exercícios avançados de dados geoespaciais com Folium e APIs reais — terremotos (USGS), densidade populacional em Pernambuco (IBGE), atlas mundial (Banco Mundial), Citi Bike (NYC) e clima mundial (Open-Meteo).
* **`visualization_7/`**: Resolução modularizada da Avaliação 1 (AV1) — escolha de gráficos e eixo truncado, `Figure`/`Axes`, distribuições/outliers (IQR), Palmer Penguins (Seaborn) e Grammar of Graphics / Plotly.

## 🛠️ Tecnologias Utilizadas

* **Manipulação de dados**: `pandas`, `numpy`, `requests`, `geopandas`
* **Visualização estática e interativa**: `matplotlib`, `seaborn`, `plotnine`, `plotly`
* **Mapas geoespaciais**: `folium`
* **Dashboards e aplicações**: `dash`, `streamlit`
* **Machine Learning e diagnóstico**: `scikit-learn`, `yellowbrick`
* **Ambiente**: `jupyter`

## 🚀 Como Executar Localmente

```bash
# Clonar o repositório
git clone https://github.com/MaiccGms8/data-visualization.git
cd data-visualization

# Criar e ativar o ambiente virtual
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\activate   # Windows

# Instalar as dependências
pip install -r requirements.txt
```

Depois, abra os arquivos `.ipynb` no VS Code ou Jupyter Lab/Notebook e execute as células.
* Os mapas HTML gerados pelo Folium são salvos automaticamente nas subpastas `outputs/` dentro de `visualization_6/` e `visualization_7/`.