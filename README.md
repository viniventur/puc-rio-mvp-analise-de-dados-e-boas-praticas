<div align="center">

<img src="imagens/logo-puc-rio.png" alt="PUC-Rio" width="100">

# MVP de Análise de Dados e Boas Práticas

**Título do projeto:** Classe de score de crédito, histórico de pagamento e endividamento<br>
**Nome:** Vinícius de Oliveira Cunha Ventura<br>
**Matrícula:** 4052026001771<br>
**Versão entregue:** v1.0, dezembro de 2026

[Google Colab](https://colab.research.google.com/drive/12vUdMFgrEac-Y5vOKAyNwWtVWR6pkvNw?usp=sharing) · [Base no Kaggle](https://www.kaggle.com/datasets/parisrohan/credit-score-classification)

</div>

## Objetivo

Descrever como a classe de score de crédito (ruim, padrão ou bom) se relaciona com o histórico de pagamento e com o endividamento do cliente e preparar os dados para um futuro modelo de classificação.

## Perguntas

- **H1.** A classe de score varia com o histórico de pagamento, medido pelo atraso médio em dias e pelo número de pagamentos atrasados?
- **H2.** A classe de score varia com o endividamento, medido pela dívida em aberto e pela razão de utilização do crédito?
- **H3.** A classe de score varia com o número de cartões de crédito do cliente?

## Dados

- **Fonte:** *Credit score classification*, de Rohan Paris, no Kaggle (versão 1, 2022), licença CC0 1.0.
- **Arquivo:** `train.csv`, com 100.000 linhas e 28 colunas. O notebook lê a cópia comprimida em `dados/credit_score_train.csv.gz`.
- **Unidade:** um cliente em um mês, com 12.500 clientes de janeiro a agosto, sem ano informado.
- **Recorte:** nenhuma linha é excluída. As colunas Name e SSN saem na carga, porque identificam pessoas.

## Resultados

| Pergunta | Resposta | Evidência principal |
|---|---|---|
| H1 | Sim | A mediana do atraso é de 27 dias no grupo ruim e 10 no bom. O grupo ruim vai de 7,4% dos registros sem atraso a 64,7% acima de 45 dias. |
| H2 | Em parte | A dívida em aberto tem mediana de 1.945,35 no grupo ruim e 736,47 no bom. A utilização do crédito fica perto de 32% nas três classes. |
| H3 | Sim | A mediana é de 7 cartões no grupo ruim e 4 no bom. Contas, empréstimos e consultas seguem o mesmo padrão. |

As análises são descritivas e indicam associação, e não causa. A confirmação com testes estatísticos, com um registro por cliente, fica como próximo passo.

## Pré-processamento

| Decisão | Escolha |
|---|---|
| D1. Divisão em treino e teste | Por cliente, com 80% dos clientes no treino e 20% no teste, estratificada pela classe de agosto. Nenhum cliente fica nos dois conjuntos. |
| D2. Valores implausíveis | Troca pelo valor plausível do mesmo cliente no mês anterior, ou no seguinte quando não há anterior. |
| D3. Valores ausentes | Preenchimento pela mesma regra da D2. |

- `salario_mensal` sai por redundância com `renda_anual` (Spearman de 0,994 no treino).
- `mix_credito` recebe codificação ordinal, e as demais categóricas, *one-hot*, com os codificadores ajustados no treino.
- O resultado tem 80.000 registros no treino e 20.000 no teste, com 40 colunas em X, e é gravado em `credit_score_tratado.csv.gz`.
- Padronização, balanceamento e validação cruzada ficam para a etapa de modelagem.

## Como executar

Abra o [notebook no Colab](https://colab.research.google.com/drive/12vUdMFgrEac-Y5vOKAyNwWtVWR6pkvNw?usp=sharing) e use *Ambiente de execução > Executar tudo*. Os dados vêm deste repositório, sem credencial do Kaggle. O notebook usa pandas, NumPy, Matplotlib, seaborn e scikit-learn, com as versões impressas na seção 3.
