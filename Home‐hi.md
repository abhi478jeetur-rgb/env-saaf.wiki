🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-pt-br) · **हिंदी** · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-zh-cn)

# env-saaf Wiki

env-saaf के documentation wiki में आपका स्वागत है।

**env-saaf** Node.js के लिए एक zero-dependency environment variable validator है। यह startup पर ही fail हो जाता है — एक साफ़ error के साथ जिसमें हर problem listed होती है — और **typed** values लौटाता है। यानी `DEBUG=false` एक असली boolean होता है और `PORT` एक असली number, ऐसी strings नहीं जो production में जाकर परेशान करें।

## Quick start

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

## Wiki pages

- [[Getting-Started-hi]] — install करना, आपका पहला schema, `.env` file load करना
- [[CLI-Guide-hi]] — `check`, `scan`, `example` और `init` commands, flags और exit codes
- [[Types-Reference-hi]] — हर supported type और schema option
- [[FAQ-and-Troubleshooting-hi]] — आम `.env` problems और env-saaf उन्हें कैसे handle करता है
- [[Contributing-Guide-hi]] — issue कैसे चुनें और pull request कैसे भेजें

## Links

- Repository: https://github.com/abhi478jeetur-rgb/env-saaf
- npm: https://www.npmjs.com/package/env-saaf
- Discussions: https://github.com/abhi478jeetur-rgb/env-saaf/discussions
- Issues: https://github.com/abhi478jeetur-rgb/env-saaf/issues