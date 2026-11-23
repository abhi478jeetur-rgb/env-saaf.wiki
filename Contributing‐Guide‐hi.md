🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Contributing-Guide) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Contributing-Guide-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Contributing-Guide-pt-br) · **हिंदी** · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/Contributing-Guide-zh-cn)

# Contributing Guide

हर size का contribution स्वागत योग्य है — एक line का fix भी गिना जाता है।

## यहाँ से शुरू करें

1. [`good first issue`](https://github.com/abhi478jeetur-rgb/env-saaf/labels/good%20first%20issue) label वाला कोई open issue चुनें।
2. Issue पर comment करके उसे claim करें, ताकि दो लोग एक ही काम शुरू न कर दें।
3. Repository में [CONTRIBUTING.md](https://github.com/abhi478jeetur-rgb/env-saaf/blob/main/CONTRIBUTING.md) पढ़ें।

## Project के नियम

- **Zero dependencies.** नए features सिर्फ़ Node.js built-ins से बनने चाहिए।
- **Tests pass होने चाहिए।** Pull request खोलने से पहले `npm test` चलाएँ (यह `node test.js` और TypeScript checks चलाता है)।
- **एक pull request में एक ही focused change।** छोटे pull requests सबसे जल्दी review और merge होते हैं।
- User-visible changes के लिए `CHANGELOG.md` के `Unreleased` section में एक line जोड़ें।

## इसके बाद

Pull request `main` के against खोलें, बताएँ कि आपने क्या बदला और यह किस issue को fix करता है (जैसे `Fixes #123`), और maintainer उसे review करेगा। मदद के लिए धन्यवाद।