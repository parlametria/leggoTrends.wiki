# Cálculo da pressão

O leggoTrends calculava a pressão das proposições com base no score retornado pelo Google Trends. Atualmente esse cálculo considera apenas os índices retornados pelo leggo-twitter que usa os dados do Twitter. Fizemos um relatório com a versão final desse cálculo e a pressão resultante em algumas proposições, é possível visualizá-lo neste link: https://parlametria.github.io/leggoTrends/nova_pressao.html

## Índices utilizados

A API do leggo-twitter retorna o **total de engajamento** e o **número de diferentes de usuários** que tweetaram sobre cada proposição monitorada agregado por semana nos últimos 3 meses. O total do engajamento é obtido com a soma de likes, retweets e replies que cada tweet teve. É importante mencionar que não coletamos os tweets de todos os usuários no Twitter, apenas de um conjunto de contas de interesse do Parlametria.

## Fórmula

Depois de obtidos os dados, são feitos alguns processamentos nos índices e a formúla final do cálculo é a seguinte:

```pressao = 0.5 * num_usuarios_normalizado + 0.5 * log2_engajamento_normalizado```

onde:
 - `num_usuarios_normalizado`: é obtido divindo o nº de usuários de cada proposição pelo maior valor obtido durante a semana (considerando todas as proposições);
 - `log2_engajamento_normalizado`: é obtido aplicando uma escala logarítmica no engajamento e depois feita a normalização similar à descrita acima: divindo esse valor pelo maior engajamento obtido durante a semana e considerando todas as proposições.
