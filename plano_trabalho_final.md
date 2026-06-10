# Plano de Implementação — Trabalho Final de Tópicos Especiais em Computação

## Informações Gerais

- **Disciplina:** Tópicos Especiais em Computação
- **Período/Turma:** 2025.1 / ADS-5
- **Instituição:** IFPI — Campus Teresina Central
- **Entrega:** 17/07/2025
- **Formato:** Um único notebook `.ipynb` com células separadas por etapa

---

## Título do Trabalho

**Comparação de Algoritmos Supervisionados em Múltiplas Bases de Dados: Uma Análise com Árvores de Decisão, Naive Bayes e K-Nearest Neighbors**

---

## Objetivo Geral

Analisar o desempenho de três algoritmos supervisionados (Árvore de Decisão, Naive Bayes e KNN) aplicados a diferentes conjuntos de dados, utilizando métricas de avaliação para identificar os pontos fortes e fracos de cada técnica em cenários distintos.

---

## O Que Precisa Ser Feito

### Arquivo de saída

- `trabalho_final.ipynb` — notebook único com TODAS as etapas abaixo separadas em células (markdown para títulos/explicações, code para código)

### Bibliotecas a utilizar

- `scikit-learn` (algoritmos, métricas, datasets)
- `pandas` (manipulação de dados)
- `matplotlib` (gráficos)
- `seaborn` (gráficos avançados)
- `numpy` (operações numéricas)

---

## Estrutura do Notebook (célula por célula)

### Célula 1 — Markdown: Título e Introdução
- Título do trabalho
- Objetivo geral
- Descrição das bases de dados usadas
- Descrição dos algoritmos comparados
- Descrição das métricas utilizadas (Acurácia, Precisão, Revocação, F1-Score)

### Célula 2 — Code: Importação de Bibliotecas
- Importar: numpy, pandas, matplotlib, seaborn, sklearn (datasets, model_selection, preprocessing, tree, naive_bayes, neighbors, metrics)
- Configurar estilo dos gráficos
- Suprimir warnings

### Célula 3 — Code: Funções Auxiliares
Criar funções reutilizáveis (conforme sugerido no enunciado):
- `explorar_dataset(df, nome, target_col)` — mostra shape, head, describe, valores nulos, distribuição das classes, e plota histogramas/boxplots
- `encontrar_melhor_k(X_train, X_test, y_train, y_test, k_max=21)` — testa valores ímpares de K de 1 a k_max, retorna o melhor K e plota gráfico de acurácia vs K
- `treinar_e_avaliar(X_train, X_test, y_train, y_test, feature_names, target_names, nome)` — treina os 3 algoritmos, calcula métricas, retorna DataFrame de resultados e dicionário de modelos treinados
- `plotar_matrizes_confusao(modelos, X_test, y_test, target_names, nome)` — plota 3 matrizes de confusão lado a lado
- `plotar_metricas(resultados_df, nome)` — gráfico de barras agrupadas das 4 métricas por algoritmo
- `exibir_regras_arvore(modelo_dt, feature_names, target_names, nome)` — exibe regras textuais (export_text) e plota a árvore visual (plot_tree com max_depth=3)

### Célula 4 — Code: Dicionário para armazenar todos os resultados
- `todos_resultados = {}` — será preenchido a cada dataset processado

---

### DATASET 1: IRIS

#### Célula 5 — Markdown: Título da seção Iris
#### Célula 6 — Code: Carregamento e exploração do Iris
- `load_iris()` do sklearn
- Criar DataFrame, chamar `explorar_dataset()`
- Plotar correlação entre features (heatmap)

#### Célula 7 — Code: Treinar e avaliar no Iris
- `train_test_split(test_size=0.3, random_state=42)`
- Árvore de Decisão: treinar com dados **não normalizados** (escala não afeta árvores)
- Naive Bayes: treinar com dados **não normalizados** (GaussianNB lida com escala)
- KNN: treinar com dados **normalizados** via StandardScaler (algoritmo baseado em distância)
- Chamar `treinar_e_avaliar()`, salvar em `todos_resultados['Iris']`
- Exibir tabela de métricas

#### Célula 8 — Code: Matrizes de confusão do Iris
- Chamar `plotar_matrizes_confusao()`

#### Célula 9 — Code: Gráfico de métricas do Iris
- Chamar `plotar_metricas()`

#### Célula 10 — Code: Regras da Árvore de Decisão do Iris
- Chamar `exibir_regras_arvore()`
- Mostrar regras textuais E árvore visual

---

### DATASET 2: BREAST CANCER WISCONSIN

#### Célula 11 — Markdown: Título
#### Célula 12 — Code: Carregamento e exploração
- `load_breast_cancer()` do sklearn
- Explorar, plotar correlação (selecionar top features pois tem 30)

#### Célula 13 — Code: Treinar e avaliar
#### Célula 14 — Code: Matrizes de confusão
#### Célula 15 — Code: Gráfico de métricas
#### Célula 16 — Code: Regras da Árvore de Decisão

---

### DATASET 3: WINE

#### Célula 17 — Markdown: Título
#### Célula 18 — Code: Carregamento e exploração
- `load_wine()` do sklearn

#### Célula 19 — Code: Treinar e avaliar
#### Célula 20 — Code: Matrizes de confusão
#### Célula 21 — Code: Gráfico de métricas
#### Célula 22 — Code: Regras da Árvore de Decisão

---

### DATASET 4: DIGITS

#### Célula 23 — Markdown: Título
#### Célula 24 — Code: Carregamento e exploração
- `load_digits()` do sklearn
- Exploração especial: plotar amostras de dígitos (imagens 8x8) em vez de heatmap de correlação (64 features seria ilegível)

#### Célula 25 — Code: Treinar e avaliar
#### Célula 26 — Code: Matrizes de confusão
#### Célula 27 — Code: Gráfico de métricas
#### Célula 28 — Code: Regras da Árvore de Decisão
- Para Digits, a árvore será muito grande — limitar exibição com `max_depth=4`

---

### DATASET 5: HEART DISEASE

#### Célula 29 — Markdown: Título
#### Célula 30 — Code: Carregamento e exploração
- Usar `fetch_openml('heart-statlog', version=1)` do sklearn
- Tratar tipos de dados se necessário

#### Célula 31 — Code: Treinar e avaliar
#### Célula 32 — Code: Matrizes de confusão
#### Célula 33 — Code: Gráfico de métricas
#### Célula 34 — Code: Regras da Árvore de Decisão

---

### DATASET 6: PENGUINS (a critério do grupo)

#### Célula 35 — Markdown: Título + justificativa da escolha
- Justificar: dataset real com variáveis mistas (numéricas e categóricas), valores nulos, e boa diversidade para testar pré-processamento

#### Célula 36 — Code: Carregamento e exploração
- `sns.load_dataset('penguins')`
- Remover valores nulos (`.dropna()`)
- Codificar variáveis categóricas com `LabelEncoder` (species, island, sex)
- Explorar dataset tratado

#### Célula 37 — Code: Treinar e avaliar
#### Célula 38 — Code: Matrizes de confusão
#### Célula 39 — Code: Gráfico de métricas
#### Célula 40 — Code: Regras da Árvore de Decisão

---

### COMPARAÇÃO GERAL DOS RESULTADOS

#### Célula 41 — Markdown: Título da seção de comparação

#### Célula 42 — Code: Tabela comparativa geral
- Montar DataFrame com todos os resultados de todos os datasets e algoritmos
- Exibir tabela formatada
- Destacar melhor algoritmo por dataset e por métrica

#### Célula 43 — Code: Gráfico comparativo — Acurácia por dataset
- Gráfico de barras agrupadas: eixo X = datasets, barras = algoritmos, eixo Y = acurácia

#### Célula 44 — Code: Gráfico comparativo — Todas as métricas
- Subplots 2x2 (Acurácia, Precisão, Revocação, F1-Score), cada um com barras agrupadas por dataset

#### Célula 45 — Code: Heatmap de desempenho
- Heatmap mostrando F1-Score (ou acurácia) de cada algoritmo em cada dataset
- Cores indicando desempenho alto/baixo

#### Célula 46 — Code: Ranking dos algoritmos
- Contar quantas vezes cada algoritmo foi o melhor em cada métrica
- Exibir ranking final

---

### DISCUSSÃO E CONCLUSÃO

#### Célula 47 — Markdown: Discussão dos Resultados
Abordar os seguintes pontos:
- Qual algoritmo teve melhor desempenho geral?
- Em quais cenários cada algoritmo se destacou?
- Como o número de features/classes/amostras afetou o desempenho?
- Árvore de Decisão: interpretabilidade vs desempenho
- Naive Bayes: suposição de independência impactou?
- KNN: como o valor de K variou entre datasets?
- Limitações da análise

#### Célula 48 — Markdown: Conclusão
- Resumo das principais descobertas
- Recomendações sobre quando usar cada algoritmo
- Considerações finais

---

## Detalhes Técnicos Importantes

### Pré-processamento
- **StandardScaler** apenas para KNN (baseado em distância)
- **DT e NB** usam dados sem normalização
- Divisão: 70% treino / 30% teste (`random_state=42`)

### Árvore de Decisão
- **OBRIGATÓRIO exibir as regras geradas** (mencionado explicitamente no enunciado)
- Usar `sklearn.tree.export_text()` para regras textuais
- Usar `sklearn.tree.plot_tree()` para visualização gráfica
- Limitar `max_depth=3` na visualização para legibilidade

### KNN
- **Testar diferentes valores de K** (mencionado nas dicas)
- Testar K de 1 a 21 (apenas ímpares)
- Plotar gráfico de acurácia vs K para cada dataset
- Usar o melhor K encontrado

### Métricas
- Usar `average='weighted'` para problemas multiclasse
- Apresentar: Acurácia, Precisão, Revocação, F1-Score
- Mostrar `classification_report` completo para cada modelo

### Gráficos Obrigatórios
1. Distribuição das classes por dataset
2. Heatmap de correlação (quando aplicável)
3. Acurácia vs K para KNN
4. Matrizes de confusão (3 por dataset)
5. Barras de métricas por dataset
6. Comparação geral entre datasets
7. Heatmap de desempenho final
8. Visualização da árvore de decisão

---

## Critérios de Avaliação (do enunciado)

| Critério | Peso |
|---|---|
| Correção no uso dos algoritmos | 20% |
| Análise das métricas e resultados | 30% |
| Clareza e organização do código | 15% |
| Qualidade da discussão e conclusão | 25% |
| Apresentação oral | 10% |
