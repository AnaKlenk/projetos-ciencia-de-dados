# Classificação binária com análise de ponto de corte

Trabalho em grupo (A2) sobre classificação em duas classes, com um programa reutilizável que gera histogramas para analisar o ponto de corte.

## Bases
| Base | O que se quer prever |
|---|---|
| SMS Spam Collection | se a mensagem é spam ou não |
| Breast Cancer Wisconsin | se o tumor é maligno ou benigno |
| UCI Bank Marketing | se o cliente vai aderir à oferta do banco |

## Tratamentos
- **SMS:** 403 mensagens duplicadas (de 5.572) foram removidas antes da divisão da base.

## Histogramas do ponto de corte
As barras vermelhas usam o total de positivos reais como denominador, então somam 100%. Essa escolha segue a correção feita pelo professor em aula e difere do item (vii) do enunciado.

## Metodologia
1. Separação em treino e teste.
2. Comparação de três algoritmos por base.
3. Otimização de parâmetros com validação cruzada de 5 folds.
4. Avaliação com acurácia, precisão, recall, F1 e ROC-AUC.
5. Explicabilidade com SHAP.
6. Dois pontos de corte (t1 e t2): negativo automático, análise manual e positivo automático.

## Resultados
| Base | Algoritmos comparados | Melhor | F1 | Acurácia | ROC-AUC | t1 / t2 |
|---|---|---|---|---|---|---|
| SMS | Random Forest, Regressão Logística, Naive Bayes | Random Forest | 0,9176 | 97,85% | 0,9888 | 0,35 / 0,65 |
| Breast Cancer | Random Forest, Regressão Logística, SVM | SVM (RBF) | 0,9608 | 97,20% | 0,9948 | 0,05 / 0,70 |
| Bank Marketing | Random Forest, Regressão Logística, Gradient Boosting | Random Forest | 0,3556 | 84,62% | 0,7459 | 0,10 / 0,55 |

- **SMS:** cerca de 92% das mensagens decididas automaticamente; 8,33% para análise manual. Palavras como *call, free, text, claim* e *stop* puxam para spam.
- **Breast Cancer:** precisão de 100%. Textura e irregularidade dos núcleos pesam na previsão. O t1 baixo reduz o risco de liberar um tumor maligno.
- **Bank Marketing:** só 11,52% aderiram. A variável `duration` foi removida para evitar vazamento de dados. `poutcome_success` foi o fator mais importante, e a faixa prioritária teve cerca de 39,36% de adesão.

## Limitação
No SMS, o TF-IDF foi ajustado antes da validação cruzada. O ideal é incluí-lo em um Pipeline para evitar vazamento entre as divisões.

## Como executar
1. Abra os notebooks no Google Colab ou no Jupyter.
2. Coloque as bases no caminho que o notebook espera.
3. Execute as células em ordem.
