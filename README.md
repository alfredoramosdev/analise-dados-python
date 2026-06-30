# Análise de Dados com Python

Estudos de análise de dados com Python e Pandas, desenvolvidos no Google Colab.

## 📊 Sobre o projeto

Este notebook explora um dataset fictício de vendas, aplicando técnicas de análise exploratória, limpeza de dados e visualização para extrair insights sobre o comportamento de vendas.

## 🛠️ Tecnologias utilizadas

- **Python**
- **Pandas** — manipulação e análise de dados
- **NumPy** — operações numéricas
- **Matplotlib / Seaborn** — visualização de dados
- **Google Colab** — ambiente de desenvolvimento

## 🔍 O que foi feito

- Importação e exploração inicial dos dados (estrutura, tipos, valores nulos)
- Tratamento de formatação numérica brasileira (vírgula como separador decimal)
- Filtros simples e compostos
- Agrupamentos e estatísticas descritivas (média, soma, contagem) por categoria
- Criação de coluna derivada classificando clientes como **VIP** ou **Não VIP** com base no valor da venda
- Extração de informações de data (ano, mês, dia, dia da semana)
- Visualizações: gráficos de barras, histogramas, pizza, área, boxplots e dispersão
- Comparação de faturamento entre clientes VIP e não VIP por categoria

## 📈 Principais insights

- Clientes classificados como VIP representam uma parcela menor da base, mas concentram a maior parte do faturamento
- A categoria Eletrônicos apresenta o maior ticket médio entre as vendas
- Não há padrão sazonal forte por dia da semana, mas algumas categorias variam mais que outras

## 📁 Estrutura

```
notebooks/
└── analise-dados.ipynb
```

## 🚀 Como executar

1. Abra o notebook no [Google Colab](https://colab.research.google.com/github/alfredoramosdev/analise-dados-python/blob/main/notebooks/analise-dados.ipynb)
2. Faça upload do arquivo CSV correspondente quando solicitado
3. Execute as células em ordem

---

Projeto desenvolvido para fins de estudo e prática de análise de dados.
