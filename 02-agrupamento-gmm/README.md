# Grupo 4 — Perfis de compradores com misturas gaussianas (GMM)

## Objetivo
Descobrir quantos componentes de um GMM descrevem os gastos de 440 clientes de um distribuidor em Portugal, e que perfis aparecem.

**Resposta:** K = 3 com covariância full (escolhido pelo BIC): dois perfis de compra e um componente de clientes irregulares.

## Base
[Wholesale Customers, UCI (id 292)](https://archive.ics.uci.edu/dataset/292/wholesale+customers): 440 clientes × 8 colunas, sem ausentes nem duplicados.

- **Usadas no ajuste:** Fresh, Milk, Grocery, Frozen, Detergents_Paper, Delicassen (gastos anuais em u.m.).
- **Só na validação externa:** Channel e Region.

## Método
1. log(1+x) nos 6 gastos, para reduzir a assimetria.
2. Padronização z-score. Clientes atípicos (18 com |z| > 3) foram mantidos.
3. GMM com algoritmo EM, n_init = 10, semente 42.
4. Comparação de K = 1…8 e covariâncias full/tied/diag/spherical por BIC, AIC e validação cruzada de 5 folds (silhouette como apoio).

## Resultados
| Configuração | Parâmetros | BIC | AIC | LL em CV |
|---|---|---|---|---|
| **K = 3 full (escolhida)** | 83 | 6.269 | 5.930 | −6,93 |
| K = 4 full | 111 | 6.304 | 5.850 | −6,86 |
| K = 2 full | 55 | 6.434 | 6.210 | −7,25 |
| K = 6 diag | 77 | 6.514 | 6.199 | −7,25 |

| Componente | Clientes | Perfil | Horeca / Varejo |
|---|---|---|---|
| C2: perecíveis | 224 | 70% do gasto em Fresh + Frozen | 214 / 10 |
| C3: mercearia | 150 | 73% em Grocery, Milk e Detergents_Paper | 28 / 122 |
| C1: heterogêneo | 66 | covariância larga, reúne os atípicos | 56 / 10 |

- 61 clientes (13,9%) têm probabilidade máxima abaixo de 0,8, ou seja, ficam entre perfis.
- ARI com Channel = 0,43; com Region, cerca de 0.

## Limitações
- K não é estável: em 50 reamostras bootstrap, o BIC escolheu K entre 3 e 6 (K = 3 em 17).
- O componente heterogêneo absorve atípicos; não é um terceiro perfil de compra.
- Há só gasto anual de um distribuidor, sem margem, frequência ou tempo.

## Como reproduzir
1. Abra `Grupo4_GMM_Wholesale.ipynb` no Google Colab ou no Jupyter.
2. Execute todas as células (Run all). O notebook baixa a base da UCI; sem internet, coloque `Wholesale customers data.csv` na mesma pasta.
3. Dependências: numpy, pandas, matplotlib, scikit-learn (testado com scikit-learn 1.9, pandas 3.0, matplotlib 3.11).

Os gráficos são salvos em `figs/`.

## Referências
- Cardoso, M. (2013). Wholesale customers. UCI ML Repository. doi:10.24432/C5030X
- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*, cap. 9. Springer.
- Schwarz, G. (1978). Estimating the dimension of a model. *Annals of Statistics*, 6(2).
- Akaike, H. (1974). A new look at the statistical model identification. *IEEE TAC*, 19(6).
- Kass, R. E.; Raftery, A. E. (1995). Bayes factors. *JASA*, 90(430).
