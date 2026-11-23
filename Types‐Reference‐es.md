🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference) · **Español** · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-pt-br) · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-hi) · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-zh-cn)

# Referencia de tipos

Cada entrada del esquema indica un `type`. Todos los tipos admiten `required`, `default` y `transform`.

| Tipo | Salida | Notas |
| --- | --- | --- |
| `string` | cadena | Admite `trim`, `minLength`, `maxLength`, `pattern` |
| `number` | número | Rechaza `NaN`; admite `min`, `max` |
| `int` | número | Solo números enteros; admite `min`, `max` |
| `boolean` | booleano | `true/false`, `1/0`, `yes/no`, `on/off`, `y/n` (sin distinción de mayúsculas) |
| `url` | cadena | URL absoluta; lista de protocolos permitidos opcional `protocols`, p. ej. `['https']` |
| `port` | número | Entero 0–65535 |
| `email` | cadena | Comprobación pragmática: un `@`, un punto en el dominio |
| `json` | valor analizado | Objetos, arreglos o primitivos |
| `uuid` | cadena | Forma canónica 8-4-4-4-12 |
| `hex` | cadena | Caracteres hexadecimales, sin prefijo `0x`; `length` exacto opcional |
| `ipv4` | cadena | Cuatro octetos 0–255, sin ceros a la izquierda |
| `semver` | cadena | `MAJOR.MINOR.PATCH`, prerelease/build opcionales; sin prefijo `v` |
| `base64` | cadena | Alfabeto estándar con relleno |
| `date` | `Date` | Fecha u hora ISO 8601; rechaza fechas imposibles como 2026-02-31 |
| `duration` | número (ms) | `500ms`, `30s`, `15m`, `2h`, `1d`; un número sin unidad son milisegundos |
| `host` | cadena | Nombre de host o dirección IP; sin esquema, ruta ni puerto |
| `file` | cadena | Ruta a un archivo regular existente y legible |

## Opciones útiles

- `choices` — el valor convertido debe ser uno de los valores indicados
- `pattern` — una `RegExp` que un valor de cadena debe cumplir
- `minLength` / `maxLength` — límites de longitud de la cadena
- `min` / `max` — límites de rango numérico
- `trim: false` — conservar los espacios en blanco alrededor
- `transform` — un paso personalizado después de la conversión, p. ej. dividir una lista separada por comas
- `{ strict: true }` (opción de llamada) — marcar también las variables que están definidas pero no están en el esquema, lo que detecta errores de escritura
- `{ throwOnError: false }` (opción de llamada) — devolver `{ env, errors }` en lugar de lanzar una excepción

La referencia completa y siempre actualizada es la tabla de tipos en el [README](https://github.com/abhi478jeetur-rgb/env-saaf#types-reference).