🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-es) · **Português** · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-hi) · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-zh-cn)

# Perguntas frequentes e solução de problemas

## Por que `DEBUG=false` é considerado verdadeiro no Node.js comum?

Todo valor de `process.env` é uma string, e a string `"false"` é considerada verdadeira. O tipo `boolean` do env-saaf a converte para um `false` de verdade.

## Por que meu aplicativo falhou em produção, e não na inicialização?

Sem validação, uma variável ausente só é percebida pela primeira requisição que a lê. Validar uma vez na inicialização com `validateEnv` transforma isso em um único erro claro na subida do aplicativo, listando todas as variáveis ausentes ou inválidas.

## `PORT` se comporta como string — `"3000" + 1` resulta em `"30001"`

Isso é concatenação de strings. Os tipos `port` (e `number` / `int`) retornam números de verdade.

## Meu arquivo `.env` tem uma chave duplicada

O `parseEnvFile` (e, portanto, o `loadEnv`) relata chaves duplicadas em vez de manter silenciosamente a última — duplicatas quase sempre são um erro de edição.

## Uma linha do meu arquivo `.env` não tem `=`

Isso também é relatado como erro, em vez de ser descartado silenciosamente.

## O env-saaf tem alguma dependência?

Não. Zero dependências é uma regra rígida do projeto — veja [[Contributing-Guide-pt-br]].

## Onde faço uma pergunta?

Use [Discussions](https://github.com/abhi478jeetur-rgb/env-saaf/discussions) para perguntas e ideias, e [Issues](https://github.com/abhi478jeetur-rgb/env-saaf/issues) para bugs.