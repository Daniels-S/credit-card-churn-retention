# Retenção de clientes de cartão

> Projeto em planejamento e desenvolvimento. Ainda não há modelo treinado, resultados ou dashboard implementado.

## Problema
Apoiar uma equipe de retenção com capacidade limitada a priorizar clientes de cartão para análise humana e possível contato personalizado. O sistema não envia mensagens nem toma decisões automaticamente.

## Dados
A fonte planejada é [Credit Card Customers](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers). Confirmar licença, acesso, integridade e significado temporal antes do uso. Não há promessa de previsão prospectiva: a disponibilidade dos atributos antes do churn precisa ser investigada.

## Arquitetura planejada
[Diagrama editável no draw.io](docs/pipeline-churn.drawio): CSV → Python e validação → SQL Server LocalDB via ODBC → dataset analítico → treino e avaliação → dashboard Streamlit local. Etapas são planejadas, ainda não executadas. LocalDB requer Windows; Docker e AWS ficam para evolução futura.

## Avaliação planejada
Comparar regressão logística, floresta aleatória e uma família de gradient boosting com regra de negócio e seleção aleatória. Separar teste antes do ajuste e realizar validação apenas no treino. Medir Precision@K e Recall@K, com Average Precision e ROC-AUC como apoio, sob as mesmas condições. Metas numéricas serão exploratórias, sem garantia de desempenho.

A lista simulada de clientes ativos ficará separada da avaliação histórica. O simulador financeiro usará hipóteses explícitas e não representa economia observada nem demonstra efeito causal.

## Situação
Planejamento aprovado; implementação e resultados pendentes. As instruções de execução serão adicionadas conforme o ambiente for construído e testado.
