# Dados da Olist

## Download

1. Abra o [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) e selecione a versão 2.
2. Baixe o arquivo compactado e salve-o nesta pasta com o nome `brazilian-ecommerce.zip`.
3. Abra o [notebook](../olist_ecommerce_analytics.ipynb) a partir da raiz do projeto. Ele lê os cinco CSVs abaixo diretamente do ZIP.

O ZIP e eventuais CSVs extraídos ficam fora do Git. A Olist disponibiliza a base sob a licença CC BY-NC-SA 4.0. [Fonte e licença](https://www.kaggle.com/olistbr/brazilian-ecommerce/home/)

## Tabelas utilizadas

| Arquivo | Unidade e uso |
| --- | --- |
| `olist_orders_dataset.csv` | Um registro por `order_id`, com situação e datas da compra e da entrega. |
| `olist_order_items_dataset.csv` | Um registro por `order_id` e `order_item_id`, com produto, preço e frete. |
| `olist_customers_dataset.csv` | Um registro por `customer_id`, usado para obter a UF. `customer_unique_id` permite identificar o comprador em pedidos diferentes. |
| `olist_products_dataset.csv` | Um registro por `product_id`, usado para identificar a categoria dos itens. |
| `olist_order_reviews_dataset.csv` | Avaliações associadas a `order_id`. Um pedido pode ter várias avaliações. |

## Verificações

O notebook agrega os itens por pedido antes da junção e seleciona a avaliação válida mais recente de cada pedido. A auditoria verifica a cardinalidade das junções e reconcilia os totais de mercadorias e frete.

Dos 99.441 pedidos da base, 96.478 foram entregues. Oito entregas tinham pelo menos uma das datas necessárias ausente. Entre os pedidos com prazo classificável, 646 ficaram fora da comparação de notas por falta de uma avaliação válida.
