🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting) · **Español** · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-pt-br) · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-hi) · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-zh-cn)

# Preguntas frecuentes y resolución de problemas

## ¿Por qué `DEBUG=false` es verdadero en Node.js estándar?

Todo valor de `process.env` es una cadena, y la cadena `"false"` es verdadera. El tipo `boolean` de env-saaf la convierte en un `false` de verdad.

## ¿Por qué mi aplicación falló en producción en lugar de al arrancar?

Sin validación, una variable que falta solo se nota en la primera petición que la lee. Validar una vez al arrancar con `validateEnv` lo convierte en un único error claro al iniciar, que enumera todas las variables que faltan o no son válidas.

## `PORT` se comporta como una cadena — `"3000" + 1` da `"30001"`

Eso es concatenación de cadenas. Los tipos `port` (y `number` / `int`) devuelven números de verdad.

## Mi archivo `.env` tiene una clave duplicada

`parseEnvFile` (y por tanto `loadEnv`) informa de las claves duplicadas en lugar de quedarse silenciosamente con la última — los duplicados casi siempre son un error de edición.

## Una línea de mi archivo `.env` no tiene `=`

Eso también se informa como error, en lugar de descartarse silenciosamente.

## ¿Tiene env-saaf alguna dependencia?

No. Cero dependencias es una regla estricta del proyecto — consulta la [[Contributing-Guide-es]].

## ¿Dónde puedo hacer una pregunta?

Usa [Discussions](https://github.com/abhi478jeetur-rgb/env-saaf/discussions) para preguntas e ideas, e [Issues](https://github.com/abhi478jeetur-rgb/env-saaf/issues) para errores.