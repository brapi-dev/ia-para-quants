---
description: Ficha de dados de um ativo - três preços, eventos e o que conferir antes de um teste
argument-hint: TICKER
---

Faça a ficha de dados de $ARGUMENTS. Siga as regras do `CLAUDE.md`. Período: últimos 10 anos. Nunca mostre a chave.

1. Baixe os preços diários com `includeRaw=true` e os proventos (`/api/v2/stocks/dividends`). Salve as respostas em `dados/`.
2. Três preços. Para o primeiro e o último pregão do período, mostre `rawClose`, `close` e `adjustedClose`. Calcule quanto viraram R$ 1.000 com cada um.
3. Eventos em ações. Liste cada desdobramento, grupamento e bonificação do período: data ex, tipo e fator. Confira: em cada pregão, `rawClose` dividido por `close` é igual ao produto dos fatores dos eventos com data ex depois daquele pregão? Diga em quantos pregões a conta fecha, com tolerância de 0,1%.
4. Proventos em dinheiro. Conte os proventos com data-com no período. Depois refaça o preço ajustado:
   - para cada data-com, fator = 1 − (soma dos proventos daquela data-com ÷ `close` daquele dia);
   - JCP e rendimento entram líquidos de imposto: 15%, ou 17,5% quando pagos a partir de 01/01/2026;
   - o preço refeito de um pregão é o `close` vezes os fatores das datas-com daquele dia em diante.
   Compare com `adjustedClose`. Diga em quantos pregões a diferença é menor que 0,1%. Se a conta não fechar, não ajuste nada: mostre o pregão mais recente em que ela abre e o evento daquele dia.
5. Saltos. Liste os pregões em que o `rawClose` mudou mais de 20% em um dia. Para cada um, diga se há um evento em ações na mesma data. Sem evento, escreva "movimento real, confira a notícia".
6. Calendário. Conte os pregões. Liste os pregões com volume zero e os intervalos de mais de 5 dias corridos sem pregão.
7. Escreva `fichas/<TICKER>.md` com a data do download, as tabelas e um veredito de uma linha: "limpo", ou o que falta conferir.

Este comando termina aqui. Se ele é um passo de uma pergunta maior, volte para a pergunta.
