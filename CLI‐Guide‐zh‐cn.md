🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-pt-br) · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-hi) · **简体中文**

# CLI 指南

安装 env-saaf 后，你会得到 `env-saaf` 命令。

## `env-saaf init`

创建一个起始的 `env.schema.js`（附带主要类型的注释示例）和一个配套的 `.env.example`。除非传入 `--force`，否则它拒绝覆盖已有文件。使用 `--schema <name>` 可指定不同的 schema 文件名。

## `env-saaf check`

将你的代码实际使用的变量与 `.env.example`（以及真实 `.env`，如果存在的话）进行比对。它会报告缺失、多余和未使用的 key。任何发现都会以退出码 **1** 退出，因此可以让 CI 任务失败。

添加 `--schema <file>` 还可以根据你的 schema 校验真实 `.env` 中的值。

## `env-saaf scan`

扫描一个源代码目录中的 `process.env` 使用情况，并打印找到的内容。当什么都没找到时，它会在 stderr 上说明，而不是什么都不打印。

## `env-saaf example`

根据代码扫描结果或 schema 生成 `.env.example`。加上 `--write` 会写入文件 —— 如果没有可写的内容，它会发出警告并且不写入任何文件。

## 参数

| 参数 | 含义 |
| --- | --- |
| `--json` | 机器可读的输出 |
| `--no-color` | 禁用彩色输出 |
| `--help` | 显示命令帮助（在子命令之后也能用） |
| `--version` | 打印已安装的版本 |

## 在 GitHub Actions 中使用

```yaml
- run: npm ci
- run: npx env-saaf check
```

非零退出码会让任务失败，因此逐渐偏离的 `.env.example` 会在 review 阶段被发现，而不是在生产环境中。