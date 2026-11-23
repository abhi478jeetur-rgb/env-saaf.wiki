🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-es) · **Português** · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-hi) · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-zh-cn)

# Referência de tipos

Cada entrada do schema nomeia um `type`. Todos os tipos suportam `required`, `default` e `transform`.

| Tipo | Saída | Observações |
| --- | --- | --- |
| `string` | string | Suporta `trim`, `minLength`, `maxLength`, `pattern` |
| `number` | number | Rejeita `NaN`; suporta `min`, `max` |
| `int` | number | Apenas números inteiros; suporta `min`, `max` |
| `boolean` | boolean | `true/false`, `1/0`, `yes/no`, `on/off`, `y/n` (sem distinção de maiúsculas/minúsculas) |
| `url` | string | URL absoluta; lista opcional `protocols` de protocolos permitidos, ex.: `['https']` |
| `port` | number | Inteiro de 0 a 65535 |
| `email` | string | Verificação pragmática: um `@`, um ponto no domínio |
| `json` | valor analisado | Objetos, arrays ou primitivos |
| `uuid` | string | Forma canônica 8-4-4-4-12 |
| `hex` | string | Caracteres hexadecimais, sem prefixo `0x`; `length` exato opcional |
| `ipv4` | string | Quatro octetos de 0 a 255, sem zeros à esquerda |
| `semver` | string | `MAJOR.MINOR.PATCH`, prerelease/build opcionais; sem prefixo `v` |
| `base64` | string | Alfabeto padrão com preenchimento |
| `date` | `Date` | Data ou data e hora ISO 8601; rejeita datas impossíveis, como 2026-02-31 |
| `duration` | number (ms) | `500ms`, `30s`, `15m`, `2h`, `1d`; um número puro é milissegundos |
| `host` | string | Nome de host ou endereço IP; sem esquema, caminho ou porta |
| `file` | string | Caminho para um arquivo regular existente e legível |

## Opções úteis

- `choices` — o valor convertido deve ser um dos valores listados
- `pattern` — uma `RegExp` que um valor string deve satisfazer
- `minLength` / `maxLength` — limites de comprimento da string
- `min` / `max` — limites de intervalo numérico
- `trim: false` — mantém os espaços ao redor
- `transform` — uma etapa personalizada após a conversão, ex.: dividir uma lista separada por vírgulas
- `{ strict: true }` (opção da chamada) — também sinaliza variáveis que estão definidas, mas não estão no schema, o que detecta erros de digitação
- `{ throwOnError: false }` (opção da chamada) — retorna `{ env, errors }` em vez de lançar uma exceção

A referência completa e sempre atualizada é a tabela de tipos no [README](https://github.com/abhi478jeetur-rgb/env-saaf#types-reference).