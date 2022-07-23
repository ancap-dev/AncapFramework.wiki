# Base
LanguageAPI is an API for internationalizing plugins. 

## Theory
LanguageAPI is an API to which you can make a request to receive a localized message for a specific user. Before that, the localized message must be uploaded inside the API, and the user must set the language.

Each string in LAPI has its own id - you can use it to receive and upload these strings.

The `LAPI` class is the starting point for using LAPI.

## Loading locales

    LAPI.loadLocale(
        "ru.ancap.framework.messages.example", // id of message
        "Пример локализованного сообщения на русском языке", // localized version of message
        Language.RU // language of localization
    );

## Setting the language for player

    LAPI.setupLanguage(
        Player#getName, // id of the player to save his language
        Language.RU // language, that will be setted for a player
    );

## Получение локализованного сообщения

    return LAPI.localized(
        "ru.ancap.framework.messages.example", // id of message
        Player#getName() // id of player, for what to return localized message
    );

# Using in production
However, it is not always convenient to use the above low-level operations. AncapFramework provides alternative, more convenient ways to load locales into LAPI.

## Recording locales in the form .yml file
AncapFramework provides the following locale recording standard in the form .yml file:

    language: ru

    ru:
      ancap:
        framework:
          messages:
            languages:
              ru: "русский"
              en: "английский"
            no-args: "Недостаточно аргументов. Необходимо на %COUNT% больше, чем введено."
            unknown-command: "Неизвестная команда: %COMMAND%"
            no-perms: "Для выполнения этого действия нужно иметь разрешение %PERMISSION%!"
            enter-language: "Команда /language предназначена для выбора серверного языка. Используйте её так: /language set <код языка>, где код языка может быть любым из стандарта ISO 639-1."
            incorrect-args: "Неверный аргумент \"%ARG%\"."
            language:
              change: "Твой язык изменён на %LANG%."

At the root of the file there should be an entry `language: <lang>`, indicating which language locales are described in the file. 

## Automatic loading of locales
To automatically upload locales to LAPI, name the locale files in the format `locale_<number>.yml`, where <number> are consecutive locale numbers (starting from zero) and place these files in the folder with your plugin resources. When calling the `this.loadLocales() method` from AncapPlugin's successor, these files will be automatically uploaded to the database.

# Features of the implementation of LanguageAPI in AncapPlugin
The implemented LanguageAPI in AncapPlugin allows players to independently select a server language with the command `/language set <code>`.