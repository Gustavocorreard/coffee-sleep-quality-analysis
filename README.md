# ☕ Coffee Consumption and Sleep Quality Analysis

Este projeto tem como objetivo analisar a relação entre o consumo de cafeína e a qualidade do sono, utilizando técnicas de Análise Exploratória de Dados (EDA) e modelos de Machine Learning para classificação.

O trabalho foi desenvolvido como parte de um projeto prático do curso de Ciência de Dados.

---

## 📊 Dataset

O conjunto de dados utilizado é sintético e contém informações relacionadas a hábitos de consumo de café, sono, estresse e indicadores de saúde.

Principais variáveis:
- Consumo de cafeína (mg)
- Horas de sono
- Qualidade do sono (variável alvo)
- Nível de estresse
- Atividade física
- Informações demográficas

---

## 🔍 Etapas do Projeto

### 1. Análise Exploratória de Dados (EDA)
- Verificação de dimensões, tipos e valores ausentes
- Estatísticas descritivas
- Visualização de variáveis numéricas e categóricas
- Análise de correlação (Pearson e Spearman)

### 2. Análises Comparativas
- Relação entre consumo de cafeína e horas de sono
- Comparações segmentadas por gênero e nível de estresse
- Criação de faixas de consumo de cafeína
- Identificação de padrões e insights

### 3. Pré-processamento e Modelagem
- Remoção de colunas irrelevantes
- Codificação de variáveis categóricas
- Criação de features derivadas
- Divisão em dados de treino e teste
- Treinamento de modelos de classificação

Modelos utilizados:
- Regressão Logística
- Random Forest

### 4. Avaliação dos Modelos
- Acurácia
- Matriz de confusão
- Relatório de classificação

O modelo Random Forest apresentou melhor desempenho geral.

---

## 📈 Resultados e Insights

- Foi identificada uma relação negativa entre o consumo de cafeína e as horas de sono.
- Indivíduos com maior consumo de cafeína tendem a apresentar menor qualidade do sono.
- O nível de estresse mostrou influência relevante na duração do sono.
- O modelo Random Forest demonstrou maior capacidade de capturar relações não lineares.

---

## 💡 Recomendações para o Negócio

Com base nos resultados obtidos, é possível:
- Orientar usuários com alto consumo de cafeína a reduzir a ingestão em horários próximos ao sono.
- Criar recomendações personalizadas considerando níveis de estresse e hábitos de consumo.
- Desenvolver conteúdos educativos baseados em dados para promover melhor qualidade do sono.

---

## 🛠 Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📂 Estrutura do Repositório

