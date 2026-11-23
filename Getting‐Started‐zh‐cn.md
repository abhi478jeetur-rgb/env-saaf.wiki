🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-pt-br) · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Getting-Started-hi) · **简体中文**

# 入门指南

## 安装

```bash
npm install env-saaf
```

env-saaf **零依赖**，可在纯 CommonJS 的 Node.js 项目中使用。附带 TypeScript 类型定义。

## 你的第一个 schema

在一个地方描述你的应用需要的每个变量：

```js
const { validateEnv } = require('env-saaf');

const env = validateEnv({
  PORT:      { type: 'port', required: true },
  DEBUG:     { type: 'boolean', default: false },
  API_URL:   { type: 'url', required: true },
  LOG_LEVEL: { type: 'string', choices: ['info', 'warn', 'error'], default: 'info' },
});
```

如果有任何变量缺失或无效，`validateEnv` 会抛出**一个** `EnvSaafError`，一次性列出**所有**问题 —— 在启动时，而不是在第一个生产请求到来时。

## 加载 `.env` 文件

```js
const { loadEnv } = require('env-saaf');

const env = loadEnv({
  PORT: { type: 'port', required: true },
});
```

`loadEnv` 从工作目录（或你传入的路径）读取 `.env`，支持 `${VAR}` 插值和 `${VAR:-default}` 兜底默认值、多行引号值，并可按顺序加载多个文件。

## 非抛出模式

当你想要问题列表而不是异常时：

```js
const { env, errors } = validateEnv(schema, process.env, { throwOnError: false });
```

`env` 保存所有校验通过的值；`errors` 保存错误信息。

下一篇：[[CLI-Guide-zh-cn]] · [[Types-Reference-zh-cn]]