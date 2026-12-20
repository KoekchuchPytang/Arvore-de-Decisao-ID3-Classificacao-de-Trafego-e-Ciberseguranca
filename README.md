```markdown
# 🛡️ Árvore de Decisão ID3 – Classificação de Tráfego e Cibersegurança

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit_learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-success?style=for-the-badge)

Este projeto foi desenvolvido como requisito acadêmico para a disciplina de **Ciência de Dados e Aprendizagem de Máquina**. O objetivo principal é construir e avaliar um modelo de **Árvore de Decisão ID3** capaz de classificar o tráfego de rede de computadores entre **Benigno (normal)** e **Ataque (malicioso)**, auxiliando na prevenção de incidentes de segurança.

---

## 🎯 O que foi pedido (Objetivos do Trabalho)
1. **Exploração e Preparação dos Dados:** Limpeza de variáveis redundantes ou de alta cardinalidade e tratamento de variáveis categóricas.
2. **Divisão Estratificada:** Divisão correta em conjuntos de treino (70%) e teste (30%) mantendo a proporção original das classes (estratificação).
3. **Treinamento de Modelo ID3:** Uso do critério de **Entropia (Ganho de Informação)** para simular o algoritmo ID3 clássico.
4. **Visualização Gráfica:** Exportação da árvore treinada em formato textual e gráfico para facilitar a tomada de decisão.
5. **Análise de Importância de Atributos:** Identificação dos principais fatores que caracterizam uma ameaça digital.
6. **Métricas de Avaliação:** Geração de Relatório de Classificação (Precision, Recall, F1-Score), Acurácia e Matriz de Confusão.

---

## 📊 Resultados e Desempenho do Modelo

O modelo obteve um excelente desempenho na separação das classes:

* **Acurácia Geral:** **96.07%** no conjunto de teste.
* **Análise da Matriz de Confusão:**
  * **Verdadeiros Negativos (Benignos detectados corretamente):** 2880
  * **Verdadeiros Positivos (Ataques detectados corretamente):** 2
  * **Falsos Negativos (Ataques não detectados):** 118 *(oportunidade de otimização em trabalhos futuros usando modelos mais complexos ou ajuste de limiar)*.

### 🌳 Estrutura da Árvore
A árvore gerada possui profundidade máxima de 4 níveis para manter a explicabilidade do modelo, evitando *overfitting*:

* **Nó Raiz:** `src_port` (indica que a porta de origem é o divisor inicial mais forte para o ganho de informação).
* **Atributos Mais Relevantes:**
  1. `src_port` (39.03% de importância)
  2. `dst_port` (35.20% de importância)
  3. `bytes_sent` (25.15% de importância)

---

## 🛠️ Tecnologias Utilizadas
- **Python 3**
- **Pandas** e **NumPy** para manipulação e limpeza dos dados.
- **Scikit-Learn** para modelagem, divisão estatística e métricas de avaliação.
- **Matplotlib** para plotagem gráfica da árvore e importância de atributos.

---

## 📁 Como Executar o Projeto

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   ```
2. Instale as dependências necessárias:
   ```bash
   pip install pandas numpy scikit-learn matplotlib
   ```
3. Execute o script principal ou abra o notebook no Google Colab.
```
```
