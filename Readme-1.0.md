# Arb Translator
It is an extension that translates [ARB(Application Resource Bundle)](https://github.com/google/app-resource-bundle/wiki/ApplicationResourceBundleSpecification) files using Google Translator.

## How to use
![arb translator demo - 1 0](https://github.com/nero-angela/arb-translator/assets/26322627/a53a716e-00d0-4c67-bbe7-624f10376ba2)
1. Please prepare an arb file that will be the source of translation.
1. Run `Arb Translator : Initialize`.

## Terms
- `arb` : Application Resource Bundle (abbr. ARB) is a JSON-based localization resource format.
- `languageCode` : This is a unique language identifier. Please refer to [the link](https://gist.github.com/nero-angela/37984030bcc5dd0e62dc3143bb8c053d) for a full list of supported languages.
- `sourceArb` : ARB file as translation source.
- `targetArb` : ARB file as a result of translating sourceArb into each language.
- `history` : A history of the last translated sourceArb to track changes to the sourceArb file.
- `cache` : This is a file that caches Google Translate results.

## Settings
Settings are required to use the extension, and you can easily add required settings by executing the `Arb Translator : Initialize` command.

Because settings may differ for each project, adding settings to the project workspace(`.vscode/settings.json`) is recommended.
  ```
  {
    "arbTranslator.config": {
      "arbFilePrefix": "intl_",
      "sourceArbFilePath": "/project/intl_en.arb",
      "googleAPIKey": "YOUR_GOOGLE_API_KEY",
      "targetLanguageCodeList": ["ko", "zh_CN", "fr"],
      "customArbFileName": {
        "ko", "zh_CN"
      },
      "customArbFileName": {
        "zh_CN": "intl_zh_Hant"
      }
    }
  }
  ```
### Required
- `sourceArbFilePath` : Absolute path to the source arb file you want to translate.
- `targetLanguageCodeList` : List of languageCode you want to translate. You can add the desired languageCode with the `Arb Translator : Select target language code` command.

### Optional
- `arbFilePrefix` : Arb common string to prepend to file name. (e.g. `intl_` : `intl_ko.arb`, `intl_hi.arb`, `intl_fr.arb`)
- `googleAPIKey` : This is a Google API key and is required when using the paid translation function.
- `customArbFileName` : You can customize the arb file name for languageCode in the format `{LanguageCode: CUSTOM_NAME}` and arbFilePrefix is not applied.

## Cache & History File


# Command

## Initialize
Create the initial required settings.

## Translate
### Free Translation
- Translate the source arb file using the free Google Translate API.
- An API key is not required, but the number of requests per hour is limited to approximately 100.

### Paid Translation
- Translate the source arb file using [Google Cloud Translation - Base(v2)](https://cloud.google.com/translate/docs/basic/translating-text).
- A Google API Key is required. Please refer to [the link](https://cloud.google.com/translate/docs/setup) for information on how to obtain the key.

### Translation rules
- Get the `key` and `value` of the `sourceArb` file one by one.
- if the `key` contains `@`, it will not be translated.
- If the `key` does not exist in the `targetArb` file, the translation result is added.
- If the `value` in the `history` file and the `value` in `sourceArb` are different, replaces the `value` of the entire `targetArb` with the translation result.

### History & Cache
- `.vscode/arb-translator/history.json` : A history of the last translated sourceArb to track changes to the sourceArb file.
  ```
  {
    "data": {
      "@@locale": "en",
      "helloWorld": "hello world"
      "happyNewYear": "Happy new year",
    }
  }
  ```
- `.vscode/arb-translator/cache.json` : This is a file that caches Google Translate results.
  ```
  {
    "sourceArb languageCode": {
      "targetArb languageCode": {
        "sourceArb value SHA-1" : "translated text"
      }
    }
  }
  ```

## Create translation cache from arb files

## Exclude translation

# Migration guides
## Released in  1.0