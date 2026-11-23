🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-pt-br) · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Home-hi) · **简体中文**

# env-saaf Wiki

欢迎来到 env-saaf 文档 wiki。

**env-saaf** 是一个零依赖的 Node.js 环境变量校验库。它在启动时快速失败，用一条清晰的错误列出所有问题，并返回**带类型**的值 —— 因此 `DEBUG=false` 是真正的 boolean，`PORT` 是真正的 number，而不是在生产环境中咬你一口的 string。

## 快速开始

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

## Wiki 页面

- [[Getting-Started-zh-cn]] — 安装、你的第一个 schema、加载 `.env` 文件
- [[CLI-Guide-zh-cn]] — `check`、`scan`、`example` 和 `init` 命令、参数与退出码
- [[Types-Reference-zh-cn]] — 所有支持的类型和 schema 选项
- [[FAQ-and-Troubleshooting-zh-cn]] — 常见的 `.env` 问题以及 env-saaf 如何处理它们
- [[Contributing-Guide-zh-cn]] — 如何挑选 issue 并提交 pull request

## 链接

- 仓库：https://github.com/abhi478jeetur-rgb/env-saaf
- npm：https://www.npmjs.com/package/env-saaf
- Discussions：https://github.com/abhi478jeetur-rgb/env-saaf/discussions
- Issues：https://github.com/abhi478jeetur-rgb/env-saaf/issues