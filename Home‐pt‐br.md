🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-es) · **Português** · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-hi) · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-zh-cn)

# Wiki do env-saaf

Bem-vindo à wiki de documentação do env-saaf.

O **env-saaf** é um validador de variáveis de ambiente para Node.js com zero dependências. Ele falha rapidamente na inicialização, com um único erro claro que lista todos os problemas, e retorna valores **tipados** — assim, `DEBUG=false` é um booleano de verdade e `PORT` é um número de verdade, e não strings que causam problemas em produção.

## Início rápido

```bash
npm install env-saaf
```

```js
const { validateEnv } = require('env-saaf');

const env = validateEnv({
  PORT:    { type: 'port', required: true },
  DEBUG:   { type: 'boolean', default: false },
  API_URL: { type: 'url', required: true },
});

// env.PORT é um número, env.DEBUG é um booleano de verdade
```

## Páginas da wiki

- [[Getting-Started-pt-br]] — instalação, seu primeiro schema, carregando um arquivo `.env`
- [[CLI-Guide-pt-br]] — comandos `check`, `scan`, `example` e `init`, flags e códigos de saída
- [[Types-Reference-pt-br]] — todos os tipos suportados e opções de schema
- [[FAQ-and-Troubleshooting-pt-br]] — problemas comuns com `.env` e como o env-saaf lida com eles
- [[Contributing-Guide-pt-br]] — como escolher uma issue e enviar um pull request

## Links

- Repositório: https://github.com/abhi478jeetur-rgb/env-saaf
- npm: https://www.npmjs.com/package/env-saaf
- Discussions: https://github.com/abhi478jeetur-rgb/env-saaf/discussions
- Issues: https://github.com/abhi478jeetur-rgb/env-saaf/issues