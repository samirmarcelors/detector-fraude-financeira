# Detecção e Previsão de Fraudes em Transações Financeiras

Este projeto foi desenvolvido como parte dos meus estudos práticos na Pós graduação de **Ciência de Dados e Inteligência Artificial pela Faculdade Líbano**. O objetivo principal é construir um modelo de Machine Learning capaz de identificar transações fraudulentas em tempo real, mitigando prejuízos financeiros e mantendo uma boa experiência para clientes legítimos.

## 📌 O Problema de Negócio
Fraudes em serviços financeiros geram prejuízos bilionários anualmente. O grande desafio técnico deste problema é o **extremo desbalanceamento dos dados**, já que as fraudes representam geralmente menos de 1% do total de transações. Um modelo mal calibrado pode gerar muitos falsos positivos (bloquear clientes honestos) ou falsos negativos (deixar a fraude passar).

## 🚀 Tecnologias e Ferramentas Utilizadas
* **Linguagem:** Python
* **Manipulação e Análise de Dados:** Pandas, NumPy
* **Visualização de Dados:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn, XGBoost, LightGBM
* **Balanceamento de Dados:** Imbalanced-learn (SMOTE)

## 🛠️ Etapas de Desenvolvimento

1. **Análise Exploratória (EDA):** Identificação de padrões comportamentais em transações legítimas vs. fraudulentas e análise de correlação.
2. **Pré-processamento:** Tratamento de dados, normalização de variáveis de valores e tempo.
3. **Tratamento de Desbalanceamento:** Aplicação da técnica **SMOTE (Synthetic Minority Over-sampling Technique)** para equilibrar a base de dados antes do treino.
4. **Modelagem:** Treinamento e ajuste de hiperparâmetros de algoritmos de classificação (Random Forest, XGBoost e LightGBM).
5. **Avaliação:** Foco principal nas métricas de **Recall**, **Precision** e **F1-Score**, garantindo que o modelo pegue o máximo de fraudes sem gerar alarmes falsos excessivos.

## 📊 Resultados Obtidos
* O modelo final com **XGBoost** atingiu um **Recall de 92%** na identificação de fraudes.
* Redução projetada de **18% no prejuízo financeiro** em cenários simulados.
* Baixa taxa de falsos positivos, garantindo a fluidez da operação.

## ✒️ Autor
* *Samir Marcelo Esteve Marques**
* Pós Graduando MBA em Ciência de Dados e IA - Faculdade Líbano

