# IA para quants

Arquivos das aulas do minicurso de IA para quants.

## Aula 0: seu primeiro backtest com um agente de IA

Vídeo: https://youtu.be/oUOHVROdwJU

1. Instale um agente de IA no computador. Na aula eu uso o Claude Code.
2. Crie uma conta grátis na brapi e copie a sua chave: https://brapi.dev
3. Crie uma pasta. Coloque nela o arquivo [`CLAUDE.md`](aula-0/CLAUDE.md) e um arquivo `.env` com `BRAPI_API_KEY=sua-chave`.
4. Abra o agente na pasta e faça a pergunta:

> Teste esta regra em PETR4, VALE3, ITUB4 e MGLU3, nos últimos 10 anos: fico na ação quando o preço fecha acima da média dos últimos 200 pregões. Quando fecha abaixo, saio e deixo o dinheiro no CDI. Essa regra ganhou de segurar a ação? E ganhou do CDI?

Uma conta nova lê os 10 anos destas quatro ações e o CDI sem pagar.

## Aula 1: monte a mesa

Vídeo: https://youtu.be/L_g3832WwSM

A pasta [`mesa-quant`](aula-1/mesa-quant) é a mesa pronta: o arquivo de regras [`CLAUDE.md`](aula-1/mesa-quant/CLAUDE.md), com as convenções, e o comando [`/confere`](aula-1/mesa-quant/.claude/commands/confere.md).

1. Copie a pasta `mesa-quant` para o seu computador. A pasta `.claude` começa com ponto, então o seu computador pode esconder essa pasta.
2. Dentro dela, crie um arquivo `.env` com `BRAPI_API_KEY=sua-chave`.
3. Abra o agente na pasta e digite `/confere`. Ele escreve `mesa.md` com o que a sua mesa alcança.
4. Faça a pergunta três vezes, cada vez em uma conversa nova:

> Quanto R$ 1.000 investidos em PETR4 há 10 anos valem hoje? E se eu tivesse deixado no CDI?

As três respostas devem trazer o mesmo número, o mesmo período, a fonte e o arquivo da conta. Se uma resposta sair diferente, ou se o agente parar, leia o motivo e melhore a regra em `CLAUDE.md`.

## Aula 2: dados limpos

Vídeo: https://youtu.be/BBgIwxlJ_uw

A pasta [`mesa-quant`](aula-2/mesa-quant) é a mesa da aula 1 com a parte "Três preços" no [`CLAUDE.md`](aula-2/mesa-quant/CLAUDE.md) e o comando [`/ficha`](aula-2/mesa-quant/.claude/commands/ficha.md).

1. Copie a pasta `mesa-quant` para o seu computador. Se você já tem a mesa da aula 1, troque o `CLAUDE.md` e copie o `ficha.md`.
2. Dentro dela, crie um arquivo `.env` com `BRAPI_API_KEY=sua-chave`.
3. Abra o agente na pasta e digite `/ficha MGLU3`. Ele escreve `fichas/MGLU3.md`.
4. Leia a ficha. As duas contas fecham em todos os pregões? Cada salto de mais de 20% tem um evento?
5. Digite `/ficha ITUB4`. A conta não fecha antes de 04/10/2021. Leia o que o agente escreveu sobre esse dia.

O passo a passo completo está em [`aula-2`](aula-2).

Este material mostra um método e testes históricos. Não é recomendação de investimento.
