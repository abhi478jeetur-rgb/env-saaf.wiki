🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide) · **Español** · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-pt-br) · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-hi) · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-zh-cn)

# Guía de la CLI

Al instalar env-saaf obtienes el comando `env-saaf`.

## `env-saaf init`

Crea un `env.schema.js` inicial (con ejemplos comentados de los tipos principales) y un `.env.example` a juego. Se niega a sobrescribir archivos existentes a menos que pases `--force`. Usa `--schema <name>` para un nombre de archivo de esquema distinto.

## `env-saaf check`

Compara las variables que tu código realmente usa con `.env.example` (y tu `.env` real cuando existe). Informa de las claves que faltan, sobran o no se usan. Cualquier hallazgo termina con el código **1**, así que puede hacer fallar un trabajo de CI.

Añade `--schema <file>` para validar también los valores reales de `.env` contra tu esquema.

## `env-saaf scan`

Escanea un directorio de código fuente en busca de usos de `process.env` e imprime lo que encuentra. Cuando no encuentra nada, lo dice en stderr en lugar de no imprimir nada.

## `env-saaf example`

Genera un `.env.example` a partir del escaneo de tu código o de un esquema. Con `--write` escribe el archivo — y si no hay nada que escribir, avisa y no escribe ningún archivo.

## Opciones

| Flag | Significado |
| --- | --- |
| `--json` | Salida legible por máquinas |
| `--no-color` | Desactivar la salida con colores |
| `--help` | Ayuda del comando (también funciona después de un subcomando) |
| `--version` | Imprimir la versión instalada |

## En GitHub Actions

```yaml
- run: npm ci
- run: npx env-saaf check
```

Un código de salida distinto de cero hace fallar el trabajo, así que un `.env.example` desactualizado se detecta en la revisión en lugar de en producción.