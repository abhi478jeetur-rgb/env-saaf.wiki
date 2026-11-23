🌐 [English](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting) · [Español](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-es) · [Português](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-pt-br) · **हिंदी** · [简体中文](https://github.com/abhi478jeetur-rgb/env-saaf/wiki/FAQ-and-Troubleshooting-zh-cn)

# FAQ और Troubleshooting

## Plain Node.js में `DEBUG=false` truthy क्यों होता है?

हर `process.env` value एक string होती है, और string `"false"` truthy होती है। env-saaf का `boolean` type उसे असली `false` में बदल देता है।

## मेरा app startup की जगह production में fail क्यों हुआ?

Validation न हो तो missing variable का पता सिर्फ़ उस पहली request को चलता है जो उसे पढ़ती है। Startup पर `validateEnv` से एक बार validate कर लेने से यह boot के समय एक साफ़ error बन जाता है, जिसमें हर missing या invalid variable listed होता है।

## `PORT` string जैसा behave करता है — `"3000" + 1` से `"30001"` मिलता है

यह string concatenation है। `port` (और `number` / `int`) types असली numbers लौटाते हैं।

## मेरी `.env` file में एक duplicate key है

`parseEnvFile` (और इसलिए `loadEnv`) duplicate keys को चुपचाप आखिरी वाली रख लेने की जगह report करता है — duplicates लगभग हमेशा editing की गलती होते हैं।

## मेरी `.env` file की एक line में `=` नहीं है

यह भी चुपचाप drop होने की जगह एक error के रूप में report होता है।

## क्या env-saaf की कोई dependencies हैं?

नहीं। Zero dependencies project का पक्का नियम है — देखें [[Contributing-Guide-hi]]।

## सवाल कहाँ पूछूँ?

सवालों और ideas के लिए [Discussions](https://github.com/abhi478jeetur-rgb/env-saaf/discussions) और bugs के लिए [Issues](https://github.com/abhi478jeetur-rgb/env-saaf/issues) इस्तेमाल करें।