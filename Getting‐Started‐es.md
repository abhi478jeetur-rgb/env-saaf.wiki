🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started) · **Español** · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-pt-br) · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-hi) · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-zh-cn)

# Primeros pasos

## Instalación

```bash
npm install env-saaf
```

env-saaf **no tiene ninguna dependencia** y funciona en proyectos Node.js con CommonJS estándar. Incluye las definiciones de TypeScript.

## Tu primer esquema

Describe todas las variables que tu aplicación necesita, en un solo lugar:

```js
const { validateEnv } = require('env-saaf');

const env = validateEnv({
  PORT:      { type: 'port', required: true },
  DEBUG:     { type: 'boolean', default: false },
  API_URL:   { type: 'url', required: true },
  LOG_LEVEL: { type: 'string', choices: ['info', 'warn', 'error'], default: 'info' },
});
```

Si falta algo o no es válido, `validateEnv` lanza **un solo** `EnvSaafError` que enumera **todos** los problemas a la vez — al arrancar, no en la primera petición en producción.

## Cargar un archivo `.env`

```js
const { loadEnv } = require('env-saaf');

const env = loadEnv({
  PORT: { type: 'port', required: true },
});
```

`loadEnv` lee `.env` desde el directorio de trabajo (o las rutas que le pases), admite la interpolación `${VAR}` y los valores de respaldo `${VAR:-default}`, valores entre comillas de varias líneas, y puede cargar varios archivos en orden.

## Modo sin excepciones

Cuando quieres la lista de problemas en lugar de una excepción:

```js
const { env, errors } = validateEnv(schema, process.env, { throwOnError: false });
```

`env` contiene todos los valores que pasaron la validación; `errors` contiene los mensajes.

Siguiente: [[CLI-Guide-es]] · [[Types-Reference-es]]