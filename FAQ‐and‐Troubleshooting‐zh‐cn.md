🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-pt-br) · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-hi) · **简体中文**

# FAQ 与故障排查

## 为什么在纯 Node.js 中 `DEBUG=false` 是 truthy 的？

每个 `process.env` 值都是 string，而 string `"false"` 是 truthy 的。env-saaf 的 `boolean` 类型会把它转换成真正的 `false`。

## 为什么我的应用在生产环境中才失败，而不是在启动时？

没有校验时，缺失的变量只有在第一个读取它的请求到来时才会被注意到。在启动时用 `validateEnv` 校验一次，可以把这种情况变成启动时一条清晰的错误，一次性列出每个缺失或无效的变量。

## `PORT` 的行为像 string —— `"3000" + 1` 得到 `"30001"`

那是 string 拼接。`port`（以及 `number` / `int`）类型返回真正的 number。

## 我的 `.env` 文件里有一个重复的 key

`parseEnvFile`（因此 `loadEnv` 也一样）会报告重复的 key，而不是悄悄保留最后一个 —— 重复几乎总是编辑失误。

## 我的 `.env` 文件里有一行没有 `=`

这也会被报告为错误，而不是被悄悄丢弃。

## env-saaf 有任何依赖吗？

没有。零依赖是本项目的一条硬性规则 —— 见 [[Contributing-Guide-zh-cn]]。

## 我在哪里提问？

问题和想法请使用 [Discussions](https://github.com/abhi478jeetur-rgb/env-saaf/discussions)，bug 请使用 [Issues](https://github.com/abhi478jeetur-rgb/env-saaf/issues)。