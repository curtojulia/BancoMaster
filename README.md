# BancoMaster
Análise de dados financeiros e investigação do colapso do Banco Master (2023-2026).

📂 Origem e Metodologia de Dados
O projeto utiliza exclusivamente fontes de dados abertos e oficiais do Sistema Financeiro Nacional, do Banco Central do Brasil.

1. Fontes de Dados (Data Sources)
Banco Central do Brasil (BCB)

2. Processamento de Dados com Pandas
A etapa de ETL (Extract, Transform, Load) foi centralizada na biblioteca Pandas, seguindo este fluxo:

A. Extração Automática
Utilizamos scripts em Python para consumir as APIs do Banco Central em formato JSON e CSV. O Pandas permitiu a conversão imediata dessas estruturas em DataFrames, facilitando o manuseio de séries temporais complexas que, em outros sistemas, estariam limitadas a visualizações obsoletas.
