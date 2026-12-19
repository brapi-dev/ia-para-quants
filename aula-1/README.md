# Aula 1: monte a mesa

A pasta `mesa-quant` é a mesa pronta. Ela tem dois arquivos:

- `CLAUDE.md`: as regras da mesa, com as convenções.
- `.claude/commands/confere.md`: o comando `/confere`. A pasta `.claude` começa com ponto, então o seu computador pode esconder essa pasta.

## Como usar

1. Copie a pasta `mesa-quant` para o seu computador.
2. Dentro dela, crie um arquivo `.env` com uma linha: `BRAPI_API_KEY=sua-chave`. A chave está na sua conta, em https://brapi.dev
3. Abra o agente dentro da pasta e digite `/confere`. Ele escreve `mesa.md` com o que a sua mesa alcança.
4. Faça a pergunta da aula três vezes, cada vez em uma conversa nova:

> Quanto R$ 1.000 investidos em PETR4 há 10 anos valem hoje? E se eu tivesse deixado no CDI?

As três respostas devem trazer o mesmo número, o mesmo período, a fonte e o arquivo da conta. Se uma resposta sair diferente, ou se o agente parar, leia o motivo e melhore a regra em `CLAUDE.md`.

Este material mostra um método. Não é recomendação de investimento.
