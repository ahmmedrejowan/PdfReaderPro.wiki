# Languages and Translation

[![Crowdin](https://badges.crowdin.net/pdf-reader-pro/localized.svg)](https://crowdin.com/project/pdf-reader-pro)

## Available languages

| Language | In the app |
|----------|-----------|
| English | English |
| Bengali | বাংলা |
| Chinese Simplified | 中文 |
| French | Français |
| German | Deutsch |
| Irish | Gaeilge |
| Italian | Italiano |
| Japanese | 日本語 |
| Polish | Polski |
| Portuguese | Português |
| Russian | Русский |
| Spanish | Español |
| Turkish | Türkçe |

## Changing the app's language

**Settings > Language** lets you pick a language for the app only, on any Android version. Choose **Use your phone's language** to follow the system again. On Android 13 and newer the choice also appears in the system's per-app language setting, and the two stay in step.

Dates, times and counts follow the language you choose.

## Helping translate

Translations are made by the community on **[Crowdin](https://crowdin.com/project/pdf-reader-pro)**. No Git, Android Studio or coding is needed.

1. Open the [Crowdin project](https://crowdin.com/project/pdf-reader-pro) and sign in; a GitHub or Google account works.
2. Choose your language and start translating in the browser.
3. Your work is collected into a pull request on GitHub and ships in the next release.

Native speakers who review an existing language help just as much as new translators, since some languages were first translated with machine help.

### Guidelines

- Keep placeholders such as `%s`, `%1$d` and `\n` exactly as they are. They're replaced with names and numbers in the app.
- Keep translations about as short as the English. Most strings are buttons and labels on a phone screen.
- Use the everyday words people know from other apps, not formal or literal translations.
- Some terms stay as they are: **PDF Reader Pro**, PDF, GitHub, AMOLED, PNG, JPG and GPL. Crowdin highlights them.
- Screenshots of the app are attached in Crowdin, so you can see where a string appears.

### Questions and new languages

Ask in the [translation discussion](https://github.com/ahmmedrejowan/PdfReaderPro/discussions/108) if your language is missing or a string is unclear, or comment on the string in Crowdin.

## For maintainers

- `crowdin.yml` maps `app/src/main/res/values/strings.xml` to `values-<code>/strings.xml`. Crowdin syncs from the `feature` branch once a day and opens a pull request from `l10n_feature`; squash-merge it and delete the branch, and Crowdin recreates it for the next update.
- English is owned by the repository: change source strings in code, and Crowdin picks them up.
- To add a language: add it as a target language in Crowdin, then add its code to `AppLanguage.supported` and its plural rules to `PLURALS` in `.github/scripts/check_translations.py`.
- Every pull request runs `check_translations.py`, which checks each language against English: valid XML, no missing strings or plurals, matching placeholders, escaped apostrophes, and the plural forms the language needs.
