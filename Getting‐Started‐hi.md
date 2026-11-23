🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-pt-br) · **हिंदी** · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-zh-cn)

# शुरुआत करें (Getting Started)

## Install

```bash
npm install env-saaf
```

env-saaf की **zero dependencies** हैं और यह plain CommonJS Node.js projects में काम करता है। TypeScript definitions साथ में शामिल हैं।

## आपका पहला schema

अपने app को जिन variables की ज़रूरत है, उन सबको एक ही जगह describe करें:

```js
const { validateEnv } = require('env-saaf');

const env = validateEnv({
  PORT:      { type: 'port', required: true },
  DEBUG:     { type: 'boolean', default: false },
  API_URL:   { type: 'url', required: true },
  LOG_LEVEL: { type: 'string', choices: ['info', 'warn', 'error'], default: 'info' },
});
```

अगर कुछ missing या invalid है, तो `validateEnv` **एक** `EnvSaafError` throw करता है जिसमें **सारी** problems एक साथ listed होती हैं — startup पर ही, production की पहली request पर नहीं।

## `.env` file load करना

```js
const { loadEnv } = require('env-saaf');

const env = loadEnv({
  PORT: { type: 'port', required: true },
});
```

`loadEnv` working directory से `.env` पढ़ता है (या जो paths आप दें), `${VAR}` interpolation और `${VAR:-default}` fallbacks को support करता है, multiline quoted values को संभालता है, और कई files को क्रम से load कर सकता है।

## Non-throwing mode

जब आपको exception की जगह problems की list चाहिए:

```js
const { env, errors } = validateEnv(schema, process.env, { throwOnError: false });
```

`env` में वे सारी values होती हैं जो validate हो गईं; `errors` में messages होते हैं।

आगे: [[CLI-Guide-hi]] · [[Types-Reference-hi]]