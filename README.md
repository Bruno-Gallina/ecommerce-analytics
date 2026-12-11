# Vendas e entregas no e-commerce brasileiro

Quais estados e categorias concentram as vendas? Como as avaliações variam entre entregas pontuais e atrasadas? Este projeto usa Python, Pandas e Matplotlib para responder a essas perguntas com 96.478 pedidos entregues da base pública da Olist, entre 2016 e 2018.

[Abra o notebook executado](olist_ecommerce_analytics.ipynb) para ver os cálculos, as verificações e os quatro gráficos.

## Principais resultados

- **São Paulo** concentrou R$ 5,07 milhões em mercadorias, 38,3% do total dos pedidos entregues.
- **Beleza e saúde** liderou entre as categorias, com R$ 1,23 milhão em mercadorias.
- **Notas 1 ou 2** apareceram em 62,4% dos 6.381 pedidos avaliados com atraso e em 9,3% dos 89.443 avaliados no prazo. A diferença descreve a associação observada na amostra.

![Gráfico de barras. Notas 1 ou 2 em 9,3% das entregas avaliadas no prazo e em 62,4% das entregas avaliadas com atraso.](docs/atraso-e-avaliacoes.png)

Cada barra usa o total de pedidos avaliados do seu próprio grupo. As notas 3 a 5 completam os 100% em cada grupo, com 37,6% nas entregas atrasadas e 90,7% nas entregas no prazo.

## Estrutura

| Caminho | Conteúdo |
| --- | --- |
| [olist_ecommerce_analytics.ipynb](olist_ecommerce_analytics.ipynb) | Preparação dos dados, verificações, indicadores, gráficos e conclusões. |
| [data/README.md](data/README.md) | Origem da base, instruções de download e chaves das tabelas. |
| [docs/](docs/) | Gráfico do notebook usado na apresentação do projeto. |
| [requirements.txt](requirements.txt) | Versões das dependências de análise e execução. |

## Como reproduzir

Na raiz do projeto, coloque o ZIP da versão 2 da Olist em `data/brazilian-ecommerce.zip`. Consulte as [instruções para baixar a base](data/README.md). Use Python 3.13 para criar o ambiente virtual.

**Windows (PowerShell)**

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

**macOS ou Linux**

```bash
python3.13 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab
```

Abra `olist_ecommerce_analytics.ipynb` e selecione **Kernel → Restart Kernel and Run All Cells**. Para executar pelo terminal, troque `-m jupyterlab` por `-m nbconvert --to notebook --execute --inplace olist_ecommerce_analytics.ipynb`.

## Critérios da análise

| Indicador | Cálculo |
| --- | --- |
| Valor das mercadorias | Soma do preço dos itens dos pedidos entregues, sem o frete. |
| Ticket médio | Valor das mercadorias dividido pelo número de pedidos entregues. |
| Recompra | Proporção de compradores com dois ou mais pedidos entregues na janela observada. |
| Taxa de atraso | Proporção de entregas após o dia prometido, entre pedidos com as duas datas disponíveis. |
| Notas baixas | Proporção de notas 1 ou 2 entre os pedidos avaliados em cada grupo de prazo. Usamos a avaliação válida mais recente de cada pedido. |

A série mensal é agrupada pelo mês da compra. O gráfico destaca os períodos com baixa cobertura no início e no fim da base.

## Créditos

Os dados anonimizados foram disponibilizados pela Olist sob a licença CC BY-NC-SA 4.0. O projeto foi inspirado no exercício de e-commerce da Data Science Academy. [Base e licença no Kaggle](https://www.kaggle.com/olistbr/brazilian-ecommerce/home/) · [Data Science Academy](https://www.datascienceacademy.com.br/)
