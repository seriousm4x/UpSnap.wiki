## Explanation

There are two different language code formats:

- `Language Code` specifies the base language. For example: `en`
- `ISO Country Code` is defined as `language-COUNTRY`. For example: `en-US`

[datahub.io](https://datahub.io/core/language-codes#resource-ietf-language-tags) has a table for all languages.

All `language-COUNTRY` formats should inherit from the base language. See [`de`](https://github.com/seriousm4x/UpSnap/blob/master/frontend/src/lib/i18n/de/index.ts) and [`de-DE`](https://github.com/seriousm4x/UpSnap/blob/master/frontend/src/lib/i18n/de-DE/index.ts) for example.

## What to do

> [!WARNING]  
> # This section is currently outdated!
> UpSnap is migrating from typesafe-i18n to paraglide-js. This page will be updated shortly.