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

Este material mostra um teste histórico. Não é recomendação de investimento.
