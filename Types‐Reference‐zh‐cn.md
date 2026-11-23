🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-pt-br) · [हिंदी](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-hi) · **简体中文**

# 类型参考

每个 schema 条目都要指定一个 `type`。所有类型都支持 `required`、`default` 和 `transform`。

| 类型 | 输出 | 说明 |
| --- | --- | --- |
| `string` | string | 支持 `trim`、`minLength`、`maxLength`、`pattern` |
| `number` | number | 拒绝 `NaN`；支持 `min`、`max` |
| `int` | number | 只接受整数；支持 `min`、`max` |
| `boolean` | boolean | `true/false`、`1/0`、`yes/no`、`on/off`、`y/n`（不区分大小写） |
| `url` | string | 绝对 URL；可选 `protocols` 白名单，例如 `['https']` |
| `port` | number | 整数 0–65535 |
| `email` | string | 实用型校验：一个 `@`，域名中有一个点 |
| `json` | 解析后的值 | 对象、数组或基本类型 |
| `uuid` | string | 标准的 8-4-4-4-12 形式 |
| `hex` | string | 十六进制字符，不带 `0x` 前缀；可选精确 `length` |
| `ipv4` | string | 四个 0–255 的字节段，不允许前导零 |
| `semver` | string | `MAJOR.MINOR.PATCH`，可选 prerelease/build；不带 `v` 前缀 |
| `base64` | string | 带填充的标准字母表 |
| `date` | `Date` | ISO 8601 日期或日期时间；拒绝不存在的日期，例如 2026-02-31 |
| `duration` | number (ms) | `500ms`、`30s`、`15m`、`2h`、`1d`；裸数字表示毫秒 |
| `host` | string | 主机名或 IP 地址；不带 scheme、路径或端口 |
| `file` | string | 指向一个存在、可读的普通文件的路径 |

## 常用选项

- `choices` — 转换后的值必须是列出的值之一
- `pattern` — string 值必须匹配的 `RegExp`
- `minLength` / `maxLength` — string 长度限制
- `min` / `max` — 数值范围限制
- `trim: false` — 保留两端的空白字符
- `transform` — 转换之后的一个自定义步骤，例如把逗号分隔的列表拆开
- `{ strict: true }`（调用选项）— 同时标记已设置但不在 schema 中的变量，可用于发现拼写错误
- `{ throwOnError: false }`（调用选项）— 返回 `{ env, errors }` 而不是抛出异常

完整且始终最新的参考是 [README](https://github.com/abhi478jeetur-rgb/env-saaf#types-reference) 中的 Types 表格。