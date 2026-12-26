# Previsão de churn, Telecom X (Parte 2)

Modelo que aponta quais clientes de uma operadora têm maior risco de cancelar. Projeto do programa Oracle Next Education (ONE), em parceria com a Alura. A empresa é fictícia.

## Resultado

Ao ordenar os clientes pelo risco previsto, **71,2% dos que estão no grupo de maior risco (10% da base de teste) saíram de fato**. Na base toda, a evasão é de 25,7%.

![Evasão real por grupo de risco](04_Ganhos_Decil.png)

| Métrica (base de teste) | Random Forest | Regressão logística |
| --- | --- | --- |
| Recall | **72,46%** | 63,90% |
| Precisão | 53,45% | 55,58% |
| F1 | 0,6152 | 0,5945 |
| Acurácia | 76,69% | 77,58% |

Escolhi o Random Forest pelo recall: ele encontrou 32 clientes a mais entre os que saíram. O custo é a precisão, porque quase metade dos alertas é de clientes que ficariam. Os valores podem variar um pouco conforme a versão das bibliotecas.

## O que a análise mostra

- Contrato mês a mês tem 41,3% de evasão, contra 2,8% no contrato de dois anos.
- Pagamento por cheque eletrônico tem 43,8%, contra 14,8% no cartão automático.

São associações observadas nos dados, não prova de causa.

## Como foi feito

1. Leitura da base tratada na [Parte 1](https://github.com/86HenriqueSilva/Challenge-Telecom-_X)
2. One-hot encoding das categorias
3. Separação de 20% para teste, com a mesma proporção de evasão
4. Balanceamento com SMOTE, só no treino
5. Comparação dos modelos e leitura dos coeficientes

**Tecnologias:** Python, Pandas, Scikit-learn, Imbalanced-learn, Seaborn, Matplotlib

## Como executar

Abra `Challenge_Telecon_x_2_.ipynb` no Google Colab e execute as células em ordem. A base é baixada pelo próprio notebook. Se o download falhar, envie o arquivo `TelecomX_Data_Final_Ajustado.csv` deste repositório com o nome `TelecomX_Final_Limpo_v2.csv`.

## Autor

Henrique Silva | [LinkedIn](https://www.linkedin.com/in/henriquesilvatech/)
