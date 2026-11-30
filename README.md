# Análise de vendas de uma loja online de roupas masculinas

Análise exploratória em Python (pandas, matplotlib e scipy) de uma base fictícia com 400 pedidos de uma loja online de roupas masculinas, ao longo de 10 meses.

## Arquivos
- `analise_vendas_loja.ipynb`: notebook com o código, os gráficos e as conclusões
- `dados/pedidos.csv`: base de dados usada na análise

## Perguntas investigadas
1. Quais categorias mais vendem em cada mês?
2. Quais dias da semana têm mais pedidos?
3. O valor total do pedido é diferente em pedidos com e sem cupom? (teste de hipótese)

## Principais resultados
- **Pergunta 1:** Calça e Jaqueta lideraram em 4 dos 10 meses cada, e Camiseta em 2. A Calça liderou nos meses 1 a 4 e a Jaqueta nos meses 5, 7, 8 e 9.
- **Pergunta 2:** a sexta teve mais pedidos (67), seguida da segunda (66). O sábado teve menos (48). A diferença entre o maior e o menor é pequena (19 pedidos).
- **Pergunta 3:** H0: pedidos com e sem cupom têm o mesmo valor. H1: os valores são diferentes. A média foi de R$ 291,85 com cupom e R$ 253,62 sem cupom. O teste de Shapiro mostrou que os dados não são normais (p < 0,05), então foi usado o Mann-Whitney, com p = 0,037. Como p < 0,05, rejeita-se H0: há evidência de que os valores são diferentes. O teste t ficou em p = 0,052, perto do limite, então a evidência existe, mas não é muito forte.

## Como executar
1. Abra o notebook no Google Colab.
2. Envie o arquivo `dados/pedidos.csv` para o ambiente do Colab.
3. Execute todas as células (Ambiente de execução > Executar tudo).

## Observação
A base é fictícia e foi gerada por simulação no próprio notebook.
