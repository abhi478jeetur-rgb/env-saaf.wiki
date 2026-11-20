# env-saaf Wiki

Welcome to the env-saaf documentation wiki.

**env-saaf** is a zero-dependency environment variable validator for Node.js. It fails fast at startup with one clear error listing every problem, and returns **typed** values — so `DEBUG=false` is a real boolean and `PORT` is a real number, not strings that bite you in production.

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

- [[Getting Started]] — install, your first schema, loading a `.env` file
- [[CLI Guide]] — `check`, `scan`, `example` and `init` commands, flags and exit codes
- [[Types Reference]] — every supported type and schema option
- [[FAQ and Troubleshooting]] — common `.env` problems and how env-saaf handles them
- [[Contributing Guide]] — how to pick an issue and send a pull request

## Links

- Repository: https://github.com/abhi478jeetur-rgb/env-saaf
- npm: https://www.npmjs.com/package/env-saaf
- Discussions: https://github.com/abhi478jeetur-rgb/env-saaf/discussions
- Issues: https://github.com/abhi478jeetur-rgb/env-saaf/issues