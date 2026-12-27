# Titanic: limpeza e preparação de dados

Exercício de introdução ao tratamento de dados com Python, usando o dataset Titanic.

## Objetivo
Praticar as etapas básicas de preparação de dados antes de uma análise 
ou de um modelo de machine learning.

## Dados
Base com 891 passageiros, carregada diretamente por URL:
https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

## Etapas
- Estatísticas descritivas
- Identificação de valores ausentes
- Demonstração da remoção de linhas incompletas com `dropna()`
- Preenchimento das idades ausentes com a média
- Transformação logarítmica da idade (`Age_log`)
- Escalonamento Min-Max da tarifa (`Fare_normalized`)
- Funções para limpar e validar os dados

## Resultado
A coluna `Age` fica sem valores ausentes. `Cabin` (687) e `Embarked` (2) 
ainda têm valores ausentes.

## Tecnologias
Python, pandas e NumPy

## Como executar
Abra `titanic.ipynb` no Google Colab e execute todas as células em ordem.

## Próximos passos
- Tratar os valores ausentes de `Cabin` e `Embarked`
- Analisar os fatores relacionados à sobrevivência
- Criar gráficos para apresentar os resultados
