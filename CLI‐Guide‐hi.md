🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-pt-br) · **हिंदी** · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/CLI-Guide-zh-cn)

# CLI Guide

env-saaf install करने पर आपको `env-saaf` command मिलता है।

## `env-saaf init`

एक starter `env.schema.js` बनाता है (मुख्य types के commented examples के साथ) और उससे matching `.env.example` भी। यह existing files को overwrite करने से मना कर देता है, जब तक आप `--force` न दें। Schema file का दूसरा नाम चाहिए तो `--schema <name>` इस्तेमाल करें।

## `env-saaf check`

आपका code असल में जिन variables का इस्तेमाल करता है, उनकी तुलना `.env.example` से करता है (और असली `.env` मौजूद हो तो उससे भी)। यह missing, extra और unused keys report करता है। कोई भी finding मिलने पर exit code **1** आता है, इसलिए यह CI job को fail कर सकता है।

`--schema <file>` जोड़ने पर असली `.env` values आपके schema के हिसाब से validate भी होती हैं।

## `env-saaf scan`

Source code के किसी directory को `process.env` usage के लिए scan करता है और जो मिलता है वह print करता है। जब कुछ नहीं मिलता, तो यह कुछ न print करने की जगह stderr पर बता देता है।

## `env-saaf example`

आपके code scan या किसी schema से `.env.example` generate करता है। `--write` के साथ यह file लिख देता है — और अगर लिखने को कुछ न हो, तो यह warn करता है और कोई file नहीं लिखता।

## Flags

| Flag | Meaning |
| --- | --- |
| `--json` | Machine-readable output |
| `--no-color` | Coloured output बंद करें |
| `--help` | Command की help (subcommand के बाद भी काम करता है) |
| `--version` | Installed version print करें |

## GitHub Actions में

```yaml
- run: npm ci
- run: npx env-saaf check
```

Non-zero exit code job को fail कर देता है, इसलिए इधर-उधर होती `.env.example` production में नहीं, review में ही पकड़ में आ जाती है।