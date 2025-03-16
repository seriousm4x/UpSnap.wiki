## Explanation

There are two different language code formats:

- `Language Code` specifies the base language. For example: `en`
- `ISO Country Code` is defined as `language-COUNTRY`. For example: `en-US`

[datahub.io](https://datahub.io/core/language-codes#resource-ietf-language-tags) has a table for all languages.

All `language-COUNTRY` formats should inherit from the base language. See [`de`](https://github.com/seriousm4x/UpSnap/blob/master/frontend/src/lib/i18n/de/index.ts) and [`de-DE`](https://github.com/seriousm4x/UpSnap/blob/master/frontend/src/lib/i18n/de-DE/index.ts) for example.

## Adding a new language

1. Fork this repo and clone your fork
2. Create your own branch named `add-i18n-LANG`. Example
```zsh
git switch -c add-i18n-en
```
3. Go to [frontend/translations/](https://github.com/seriousm4x/UpSnap/tree/master/frontend/translations) and create a new file called `LANG.json`. Example: `en.json`
4. Do all the translations for the new language. (Take a look at existing translations and copy where needed)
5. Add your new locale to the [project.inlang settings](https://github.com/seriousm4x/UpSnap/blob/master/frontend/project.inlang/settings.json#L4).
6. Open [frontend/src/lib/stores/locale.ts](https://github.com/seriousm4x/UpSnap/blob/master/frontend/src/lib/stores/locale.ts), import your new locale at the top from [date-fns](https://github.com/date-fns/date-fns/tree/main/src/locale) and add it to [the switch statement](https://github.com/seriousm4x/UpSnap/blob/master/frontend/src/lib/stores/locale.ts#L22). Preferably in alphabetical order.
7. Add the corresponding flag emoji in the [account page](https://github.com/seriousm4x/UpSnap/blob/master/frontend/src/routes/account/%2Bpage.svelte#L18)
7. Run format and lint:
```zsh
pnpm run format
pnpm run lint
```
8. If no warnings/errors show up, commit, push and create a pull request.