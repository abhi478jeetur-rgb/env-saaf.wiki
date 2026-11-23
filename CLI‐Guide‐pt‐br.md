🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-es) · **Português** · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-hi) · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-zh-cn)

# Guia da CLI

Instalar o env-saaf disponibiliza o comando `env-saaf`.

## `env-saaf init`

Cria um `env.schema.js` inicial (com exemplos comentados dos principais tipos) e um `.env.example` correspondente. Ele se recusa a sobrescrever arquivos existentes, a menos que você passe `--force`. Use `--schema <name>` para um nome de arquivo de schema diferente.

## `env-saaf check`

Compara as variáveis que o seu código realmente usa com o `.env.example` (e com o seu `.env` real, quando ele existe). Ele relata chaves ausentes, extras e não utilizadas. Qualquer problema encontrado encerra com código **1**, então ele pode fazer um job de CI falhar.

Adicione `--schema <file>` para também validar os valores do `.env` real contra o seu schema.

## `env-saaf scan`

Examina um diretório de código-fonte em busca de usos de `process.env` e imprime o que encontra. Quando nada é encontrado, ele avisa no stderr em vez de não imprimir nada.

## `env-saaf example`

Gera um `.env.example` a partir da varredura do seu código ou de um schema. Com `--write`, ele escreve o arquivo — e, se não houver nada para escrever, ele avisa e não escreve arquivo nenhum.

## Flags

| Flag | Significado |
| --- | --- |
| `--json` | Saída legível por máquina |
| `--no-color` | Desativa a saída colorida |
| `--help` | Ajuda do comando (também funciona depois de um subcomando) |
| `--version` | Imprime a versão instalada |

## No GitHub Actions

```yaml
- run: npm ci
- run: npx env-saaf check
```

Um código de saída diferente de zero faz o job falhar, então um `.env.example` desatualizado é detectado na revisão, e não em produção.