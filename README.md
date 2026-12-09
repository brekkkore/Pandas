#  Análise de Vendas com Pandas e Matplotlib

Projeto de análise exploratória de dados (EDA) de vendas utilizando **Python**, **Pandas** e **Matplotlib** para extrair métricas gerais, filtros específicos e visualização dos produtos mais vendidos.

## Estrutura do Projeto

- `vendas - vendas.csv`: Base de dados com registros de vendas (44 linhas e 7 colunas originais).
- Notebook de análise (`.ipynb`): Código com exploração, cálculo de faturamento, filtros e geração de gráfico.

##  Colunas da Base de Dados

- `data`: Data da venda.
- `dia_semana`: Dia da semana em que a venda ocorreu.
- `produto`: Nome do item vendido (`Hot Dog`, `X-Burguer`, `Batata Frita`, `Refrigerante`, `X-Salada`, `Suco Natural`).
- `categoria`: Categoria do item (`Lanche`, `Porção`, etc.).
- `quantidade`: Quantidade de unidades vendidas no registro.
- `preco_unitario`: Preço unitário do produto.
- `pagamento`: Meio de pagamento utilizado (ex.: `Pix`).

*(Durante a análise, também é criada a coluna `total` a partir de `quantidade * preco_unitario`.)*

## Principais Análises e Insights

- **Visão geral do negócio:**
  - **Total de vendas (registros):** 44
  - **Faturamento total:** R$ 1.107,00
  - **Ticket médio:** R$ 25,16
- **Pagamentos via Pix:**
  - **Quantidade de vendas:** 26
  - **Total faturado no Pix:** R$ 685,00
- **Filtros combinados:** Consulta de lanches (`categoria == "Lanche"`) vendidos aos sábados (`dia_semana == "Sábado"`).
- **Ranking de produtos por quantidade:**
  1. **Hot Dog:** 17 unidades
  2. **Batata Frita:** 16 unidades
  3. **X-Burguer:** 15 unidades
  4. **Refrigerante:** 13 unidades
  5. **X-Salada:** 5 unidades
  6. **Suco Natural:** 4 unidades

## Visualização

É gerado um gráfico de barras (`mais_vendido.plot(kind="bar", ...)`) exibindo a **Quantidade vendida por produto** com o Matplotlib.

##  Como Executar

1. Certifique-se de ter o Python 3 instalado (o notebook foi executado em Python 3.12.10).
2. Instale as bibliotecas necessárias:
   ```bash
   pip install pandas matplotlib
