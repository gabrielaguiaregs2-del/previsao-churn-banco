# Previsão de saída de clientes de um banco

Projeto do bootcamp de Data Science da TripleTen.

## Problema
O Beta Bank está perdendo clientes e quer identificar quem tem mais chance de encerrar a conta. Meta do projeto: F1 de pelo menos 0,59 no teste.

## Dados
Dados de 10.000 clientes. Cerca de 20% encerraram a conta.

## Minha abordagem
1. Preparação dos dados e remoção de identificadores.
2. Comparação de Árvore de Decisão, Regressão Logística e Floresta Aleatória.
3. Tratamento do desbalanceamento das classes, comparando upsampling e downsampling.
4. Ajuste de hiperparâmetros na validação e avaliação final no teste.

## Resultado
Floresta Aleatória com upsampling: **F1 de 0,619 e AUC-ROC de 0,854 no teste**.

## Limitações
O F1 cai de 0,664 na validação para 0,619 no teste. O resultado vem de uma única divisão dos dados; o próximo passo seria usar validação cruzada.

## Como rodar
1. `pip install -r requirements.txt`
2. Os dados são do curso e não são publicados aqui. Arquivo de origem: `https://practicum-content.s3.us-west-1.amazonaws.com/datasets/Churn.csv`
3. Coloque o arquivo em `data/Churn.csv`, ao lado do notebook.
4. Abra `notebook.ipynb` e execute as células em ordem.

As saídas salvas no notebook são as da execução original, no ambiente do curso.

## Tecnologias
Python, pandas, scikit-learn.
