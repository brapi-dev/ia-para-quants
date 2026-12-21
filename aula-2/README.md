# Aula 2: dados limpos

A pasta `mesa-quant` é a mesa da aula 1 com duas coisas novas:

- `CLAUDE.md`: ganhou a parte "Três preços" e a pasta `fichas/`.
- `.claude/commands/ficha.md`: o comando `/ficha`. A pasta `.claude` começa com ponto, então o seu computador pode esconder essa pasta.

## Os três preços de um pregão

- `rawClose`: o preço da tela naquele dia.
- `close`: o preço na escala de hoje, depois de desdobramentos, grupamentos e bonificações.
- `adjustedClose`: o `close` com os proventos em dinheiro. É o preço que mede retorno.

## Como usar

1. Copie a pasta `mesa-quant` para o seu computador. Se você já tem a mesa da aula 1, troque o `CLAUDE.md` e copie o `ficha.md`.
2. Dentro dela, crie um arquivo `.env` com uma linha: `BRAPI_API_KEY=sua-chave`. A chave está na sua conta, em https://brapi.dev
3. Abra o agente dentro da pasta e digite `/ficha MGLU3`. Ele escreve `fichas/MGLU3.md`.
4. Leia a ficha. As duas contas fecham em todos os pregões? Cada salto de mais de 20% tem um evento?
5. Digite `/ficha ITUB4`. A conta não fecha antes de 04/10/2021. Leia o que o agente escreveu sobre esse dia.
6. Faça a ficha dos ativos do seu próximo teste.

O preço da tela (`includeRaw=true`) é do plano Pro. Uma conta grátis tem 100 pedidos de teste do Pro, e cada ficha gasta dois ou três. Se o plano recusar um pedido, o agente para e mostra a recusa.

Este material mostra um método. Não é recomendação de investimento.
