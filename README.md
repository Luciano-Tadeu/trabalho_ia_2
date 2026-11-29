# Previsão do Consumo de Energia Elétrica Residencial por Regressão Linear Múltipla

> **Trabalho Acadêmico**  
> **Disciplina:** Inteligência Artificial  
> **Curso:** Engenharia de Computação — Universidade Federal de Mato Grosso (UFMT)  
> **Docente:** Dr. Gustavo Post Sabin  

---

## 📌 Apresentação do Repositório

Este repositório contém o trabalho da disciplina de **Inteligência Artificial**, cujo objetivo é **prever o consumo anual de energia elétrica residencial (kWh)** a partir de características dos domicílios, utilizando **regressão linear múltipla** (aprendizado supervisionado).

A base de dados é o **RECS 2020** (*Residential Energy Consumption Survey*), publicado pela *U.S. Energy Information Administration* (EIA). O conjunto original possui 18.496 domicílios e 799 variáveis; após a seleção de 16 colunas, remoção de registros com `-2` (não se aplica) e tratamento de *outliers* de consumo pelo critério IQR, restaram **17.179 domicílios** e **16 variáveis** (15 preditoras + o alvo `kwh`).

**Variáveis utilizadas:**

| Grupo | Variáveis |
| :--- | :--- |
| Consumo (alvo) | `kwh` |
| Moradores | `moradores` |
| Clima | `graus_dia_frio_f`, `graus_dia_calor_f`, `temp_inverno_dia_c`, `temp_inverno_noite_c` |
| Imóvel | `total_comodos`, `area_casa_m2` |
| Quantidade de aparelhos | `ventiladores_teto`, `tvs`, `geladeiras`, `freezers`, `microondas` |
| Possui aparelho (1 sim, 0 não) | `lava_louca`, `maquina_lavar`, `secadora` |

**Principais resultados** (conjunto de teste):

| Métrica | Valor |
| :--- | :--- |
| R² (teste) | 0,3625 |
| MAE | 3.421,56 kWh |
| RMSE | 4.412,00 kWh |
| R² validação cruzada (5 folds) | 0,3523 ± 0,0053 |

O modelo explica cerca de **36%** da variabilidade do consumo, sem evidência significativa de sobreajuste. O relatório completo, com metodologia, gráficos e discussão, está em `relatorio/main.pdf`.

---

## 👥 Integrantes do Grupo

| Nome Completo | RGA |
| :--- | :--- |
| **Carlos Daniel Santana Cunha** | *202421901003* |
| **Luciano Tadeu Simões Simplicio Junior** | *202421901044* |
| **Matheus Mesquita Yukishita** | *202421901048* |

---

## 📁 Estrutura do Projeto

A organização dos diretórios do repositório está estruturada da seguinte forma:

```text
trabalho_ia_2/
├── dados/
│   ├── recs2020_public_v7.csv      # Base original (EIA RECS 2020)
│   ├── dados_pre_processado.csv    # Base limpa usada no modelo (17.179 linhas)
│   ├── dados_bruto.csv             # Arquivo reservado (vazio)
│   ├── colunas.csv                 # Dicionário das colunas selecionadas
│   └── link.md                     # Fonte e link da base
├── scripts/
│   ├── pre_processamento.py        # Limpeza, conversão de unidades e outliers
│   ├── regressao_linear.py         # Treino, métricas e coeficientes do modelo
│   ├── graficos.py                 # Geração dos 5 gráficos de análise
│   └── regressao_linear.ipynb      # Versão em notebook da análise
├── graficos/
│   ├── 01_matriz_correlacao.png
│   ├── 02_dispersao_variaveis_kwh.png
│   ├── 03_valores_reais_vs_previstos.png
│   ├── 04_residuos.png
│   └── 05_coeficientes_modelo.png
├── relatorio/
│   ├── main.tex / main.pdf         # Código-fonte e PDF do relatório
│   ├── sessoes/                    # Capítulos (introdução, metodologia, etc.)
│   ├── figuras/                    # Figuras usadas no relatório
│   ├── references.bib              # Referências bibliográficas
│   └── faeng.cls, *.sty, latexmkrc # Modelo e configurações LaTeX (UFMT)
├── requirements.txt
└── README.md
```

---

## 🚀 Como Executar o Projeto

### 1. Análise de Dados (Python)

#### Pré-requisitos
- **Python 3.9+** instalado.
- As dependências estão listadas em `requirements.txt` (`pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`).

#### Passo a Passo
1. Clone o repositório e acesse a raiz do projeto:
   ```bash
   git clone <url-do-repositorio>
   cd trabalho_ia_2
   ```
2. (Opcional, recomendado) Crie e ative um ambiente virtual:
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # Linux/macOS
   source .venv/bin/activate
   ```
3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
4. Gere a base pré-processada (execute **a partir da raiz**):
   ```bash
   python scripts/pre_processamento.py
   ```
   Isso lê `dados/recs2020_public_v7.csv` e gera `dados/dados_pre_processado.csv` e `dados/colunas.csv`.
5. Treine o modelo e veja as métricas e coeficientes (execute **dentro de `scripts/`**):
   ```bash
   cd scripts
   python regressao_linear.py
   ```
6. Gere os gráficos (também dentro de `scripts/`), salvos em `graficos/`:
   ```bash
   python graficos.py
   ```
7. Alternativamente, a análise pode ser executada célula a célula pelo notebook `scripts/regressao_linear.ipynb`.

> **Observação:** `pre_processamento.py` usa caminhos relativos à raiz, enquanto `regressao_linear.py` espera ser executado de dentro de `scripts/`.

---

### 2. Relatório do Projeto (LaTeX)

#### Opção A: PDF Pré-compilado
O relatório técnico já se encontra compilado e pronto para leitura no caminho:
- `relatorio/main.pdf`

#### Opção B: Compilando o Código-Fonte LaTeX
##### Pré-requisitos
- Uma distribuição LaTeX instalada (ex: [TeX Live](https://www.tug.org/texlive/), [MiKTeX](https://miktex.org/) ou [MacTeX](https://www.tug.org/mactex/)).
- Editor de preferência (ex: **VS Code** com extensão *LaTeX Workshop*, **Texmaker**, ou envio dos arquivos da pasta `relatorio/` para o **Overleaf**).

##### Passo a Passo (Linha de Comando)
1. Acesse o diretório do relatório:
   ```bash
   cd relatorio
   ```
2. Compile o documento utilizando `latexmk` ou `pdflatex`:
   ```bash
   latexmk -pdf main.tex
   ```
   *ou*
   ```bash
   pdflatex main.tex
   bibtex main
   pdflatex main.tex
   pdflatex main.tex
   ```
3. O arquivo final compilado será gerado em `relatorio/main.pdf`.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** [Python](https://www.python.org/)
- **Manipulação de dados:** [pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/)
- **Aprendizado de máquina:** [scikit-learn](https://scikit-learn.org/) (`LinearRegression`)
- **Visualização:** [Matplotlib](https://matplotlib.org/), [Seaborn](https://seaborn.pydata.org/)
- **Notebook:** [Jupyter](https://jupyter.org/)
- **Linguagem de Documentação:** [LaTeX](https://www.latex-project.org/) (Modelo abnTeX2 / FAENG UFMT)
- **Controle de Versão:** Git & GitHub
