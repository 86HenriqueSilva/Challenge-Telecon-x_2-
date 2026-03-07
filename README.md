Telecom X — Predição de Churn (Parte 2: Machine Learning)

Objetivo: Desenvolver um motor preditivo de alta precisão para identificar clientes em risco de evasão e propor estratégias de retenção baseadas em evidências matemáticas.
🎯 Proposta do Projeto

Após a análise exploratória (Parte 1), esta etapa foca na construção, treinamento e explicabilidade de modelos de Inteligência Artificial. O foco central não é apenas a acurácia, mas o Recall, garantindo que o maior número possível de clientes em risco seja identificado antes de abandonarem a companhia.
🛠️ Tecnologias e Ferramentas

    Linguagem: Python 3.x

    Ambiente: Google Colab / Linux Mint 

    Bibliotecas: * Scikit-Learn: Modelagem e métricas.

        Imbalanced-Learn: Balanceamento via SMOTE.

        Pandas & Numpy: Manipulação matricial.

        Seaborn & Matplotlib: Storytelling de dados.

🧬 O Pipeline de Dados

O código foi estruturado de forma modular para garantir futuras manutenções e escalabilidade:

    Ingestão e Validação: Download automatizado e verificação de integridade da base.

    Pré-processamento: Remoção de ruído (IDs) e aplicação de One-Hot Encoding.

    Balanceamento Sintético (SMOTE): Geração de dados da classe minoritária para equilibrar o aprendizado do modelo.

    Treinamento: Comparação entre Random Forest (Não-linear) e Regressão Logística (Linear).

    Explicabilidade (XAI): Mapeamento de coeficientes e importância de variáveis.

📊 Resultados e Performance

Comparamos os modelos para encontrar o equilíbrio entre precisão e sensibilidade:
Métrica	Random Forest	Regressão Logística
Acurácia	76.69%	77.58%
Recall (Sensibilidade)	72.46%	63.90%
F1-Score	0.6121	0.5840

    Veredito: O Random Forest foi selecionado como o modelo oficial de produção. Ele apresentou uma capacidade superior de "farejar" os cancelamentos reais, salvando 32 clientes a mais que o modelo linear na base de prova.

💡 Insights Estratégicos (Impacto no ROI)

A análise dos coeficientes e decis revelou o caminho para a retenção:

    Risco Crítico: Clientes com contratos "Mês a Mês" e faturas acima de R$ 80,00 têm probabilidade de evasão 3x superior à média.

    Âncoras de Retenção: Serviços de Segurança Online e Suporte Técnico reduzem drasticamente o Churn, independentemente do preço.

    Poder da IA: Ao focar nos 10% de clientes de maior risco apontados pelo modelo, a taxa de acerto do Call Center sobe para 71.2%.

🚀 Como Executar

    Clone o repositório.

    Certifique-se de ter o arquivo TelecomX_Final_Limpo_v2.csv ou utilize o link automatizado no código.

    Execute o notebook TelecomX_ML_Parte2.ipynb.

    Verifique os gráficos exportados na pasta /outputs_ml.
