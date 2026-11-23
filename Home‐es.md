🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home) · **Español** · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-pt-br) · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-hi) · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-zh-cn)

# Wiki de env-saaf

Bienvenido a la wiki de documentación de env-saaf.

**env-saaf** es un validador de variables de entorno para Node.js sin dependencias. Falla rápido al arrancar con un único error claro que enumera todos los problemas, y devuelve valores **con tipo** — así `DEBUG=false` es un booleano de verdad y `PORT` es un número de verdad, no cadenas que te muerden en producción.

## Inicio rápido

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

// env.PORT is a number, env.DEBUG is a real boolean
```

## Páginas de la wiki

- [[Getting-Started-es]] — instalación, tu primer esquema, cargar un archivo `.env`
- [[CLI-Guide-es]] — comandos `check`, `scan`, `example` e `init`, opciones y códigos de salida
- [[Types-Reference-es]] — todos los tipos admitidos y las opciones de esquema
- [[FAQ-and-Troubleshooting-es]] — problemas comunes con `.env` y cómo los maneja env-saaf
- [[Contributing-Guide-es]] — cómo elegir un issue y enviar un pull request

## Enlaces

- Repositorio: https://github.com/abhi478jeetur-rgb/env-saaf
- npm: https://www.npmjs.com/package/env-saaf
- Discussions: https://github.com/abhi478jeetur-rgb/env-saaf/discussions
- Issues: https://github.com/abhi478jeetur-rgb/env-saaf/issues