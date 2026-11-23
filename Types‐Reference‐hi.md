🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-pt-br) · **हिंदी** · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Types-Reference-zh-cn)

# Types Reference

हर schema entry एक `type` बताती है। सभी types `required`, `default` और `transform` को support करते हैं।

| Type | Output | Notes |
| --- | --- | --- |
| `string` | string | `trim`, `minLength`, `maxLength`, `pattern` support करता है |
| `number` | number | `NaN` reject करता है; `min`, `max` support करता है |
| `int` | number | सिर्फ़ whole numbers; `min`, `max` support करता है |
| `boolean` | boolean | `true/false`, `1/0`, `yes/no`, `on/off`, `y/n` (case-insensitive) |
| `url` | string | Absolute URL; optional `protocols` allowlist, जैसे `['https']` |
| `port` | number | Integer 0–65535 |
| `email` | string | आसान-सा check: एक `@`, domain में एक dot |
| `json` | parsed value | Objects, arrays या primitives |
| `uuid` | string | Canonical 8-4-4-4-12 form |
| `hex` | string | Hex characters, `0x` prefix नहीं; optional exact `length` |
| `ipv4` | string | चार octets 0–255, leading zeroes नहीं |
| `semver` | string | `MAJOR.MINOR.PATCH`, optional prerelease/build; `v` prefix नहीं |
| `base64` | string | Padding के साथ standard alphabet |
| `date` | `Date` | ISO 8601 date या datetime; नामुमकिन dates जैसे 2026-02-31 reject करता है |
| `duration` | number (ms) | `500ms`, `30s`, `15m`, `2h`, `1d`; अकेला number milliseconds होता है |
| `host` | string | Hostname या IP address; scheme, path या port नहीं |
| `file` | string | किसी existing, readable regular file का path |

## काम के options

- `choices` — coerced value listed values में से एक होनी चाहिए
- `pattern` — एक `RegExp` जिससे string value को match करना होगा
- `minLength` / `maxLength` — string length की सीमाएँ
- `min` / `max` — numeric range की सीमाएँ
- `trim: false` — आसपास की whitespace बनाए रखें
- `transform` — coercion के बाद एक custom step, जैसे comma-separated list को split करना
- `{ strict: true }` (call option) — उन variables को भी flag करें जो set हैं लेकिन schema में नहीं हैं, इससे typos पकड़ में आते हैं
- `{ throwOnError: false }` (call option) — throw करने की जगह `{ env, errors }` लौटाएँ

पूरी, हमेशा up-to-date reference [README](https://github.com/abhi478jeetur-rgb/env-saaf#types-reference) की Types table में है।