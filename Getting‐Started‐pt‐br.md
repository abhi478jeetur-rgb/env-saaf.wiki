🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-es) · **Português** · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-hi) · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-zh-cn)

# Primeiros passos

## Instalação

```bash
npm install env-saaf
```

O env-saaf tem **zero dependências** e funciona em projetos Node.js CommonJS comuns. As definições de TypeScript estão incluídas.

## Seu primeiro schema

Descreva todas as variáveis de que o seu aplicativo precisa, em um único lugar:

```js
const { validateEnv } = require('env-saaf');

const env = validateEnv({
  PORT:      { type: 'port', required: true },
  DEBUG:     { type: 'boolean', default: false },
  API_URL:   { type: 'url', required: true },
  LOG_LEVEL: { type: 'string', choices: ['info', 'warn', 'error'], default: 'info' },
});
```

Se algo estiver faltando ou for inválido, `validateEnv` lança **um único** `EnvSaafError` listando **todos** os problemas de uma vez — na inicialização, e não na primeira requisição em produção.

## Carregando um arquivo `.env`

```js
const { loadEnv } = require('env-saaf');

const env = loadEnv({
  PORT: { type: 'port', required: true },
});
```

O `loadEnv` lê o `.env` do diretório de trabalho (ou dos caminhos que você passar), suporta interpolação `${VAR}` e valores padrão `${VAR:-default}`, valores entre aspas com várias linhas, e pode carregar vários arquivos em ordem.

## Modo sem exceção

Quando você quer a lista de problemas em vez de uma exceção:

```js
const { env, errors } = validateEnv(schema, process.env, { throwOnError: false });
```

`env` contém todos os valores que foram validados; `errors` contém as mensagens.

Próximo: [[CLI-Guide-pt-br]] · [[Types-Reference-pt-br]]