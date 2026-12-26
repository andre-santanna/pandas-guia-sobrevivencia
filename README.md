# 📊 Pandas — Biblioteca para Análise de Dados em Python

Nesse material, abordaremos as principais funcionalidades de uma das bibliotecas mais importantes do Python, o **Pandas**.  
Esse guia cobre desde conceitos básicos até operações avançadas de agregação, junção de dados e séries temporais.  
Nele, utilizaremos o **Titanic Dataset** (além de exemplos práticos com séries temporais) para exemplificar os principais conceitos.

---

## 🧠 O que é o Pandas?

O Pandas é uma biblioteca open-source construída sobre o NumPy, amplamente usada em ciência de dados, engenharia de dados e análise estatística.  
Ela permite trabalhar com dados de forma semelhante a planilhas (Excel) ou tabelas de banco de dados, mas com muito mais flexibilidade, automação e poder de processamento.

---

## 📚 Tópicos Abordados no Notebook

### 🔍 1. O que é o Pandas
- Pandas x Excel (comparativo)
- Principais conceitos
- Criação de colunas e uso de funções

### 📦 2. Estruturas principais
- DataFrames e Series
- Vetorização
- Índices e alinhamento de dados
- Seleção e filtragem com `.loc` e `.iloc`
- Máscaras booleanas
- Tipos de dados (`dtype`)
- Tratamento de valores ausentes (`NaN`)

### 📌 3. Seleção de dados
- Filtros simples
- Selecionando colunas após filtro
- Filtros com mais de uma condição
- Método `.query()`
  - Uso de variáveis externas
- `df.query()` vs `df.loc[]`

### 🧩 4. Funções e Agregações
- `.apply()`
- Diferença entre aplicar funções em colunas e linhas
- Criação de colunas derivadas
- `.groupby()`
- Funções de agregação (`sum`, `mean`, `median`, etc.)

### 🔗 5. Junção de DataFrames
- Tipos de DataFrame (`Wide` vs `Long`)
- `merge`
- `join`
- `concat`
- `combine_first`

### ⏱️ 6. Séries Temporais
- Manipulação de datas e índices temporais (`DatetimeIndex`)
- Fusos horários (`tz_localize` e `tz_convert`)
- Diagnóstico visual de inércia temporal (ACF e PACF)

---

## 🚀 Como executar

1. Clone ou baixe este repositório.
2. Abra o arquivo `.py` / notebook no **Google Colab** ou em seu ambiente Python local.
3. Para a seção de séries temporais que utiliza o dataset `alucar.csv`, basta fazer o upload do arquivo na raiz do ambiente (ex.: `/content/alucar.csv` no Colab).

### 📦 Principais bibliotecas utilizadas
- `pandas`
- `numpy`
- `matplotlib` / `seaborn` (para visualização)
