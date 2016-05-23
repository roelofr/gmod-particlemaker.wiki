This plugin has support for custom localisation to help users browse through the very large settings menu.

# What files?

All the locale files can be found in the [resource][loc-files] directory, which follows the exact same structure as the Garry's Mod main game.

# How does it work?

The files are automatically read and will be sourced from the 'en' language information (if a string is not translated, the English version is shown). There are translations for the texts displayed in the tool menu, as well as all the options that can be chosen in the tool menu (/ context menu). The changelog itself is not translateable, as that would be too much of a hassle.

# How can I help?

You can help by creating a merge request for your custom locale. Note that the files are located in the `/resource/localisation/<lang>/particlemaker.properties` file, where `<lang>` is your 2-char country code (en, nl, de etc). All languages that are available in-game are available to translate into and some have already been translated for you.

By creating a merge request with your translated string you accept that you publish them under the [Apache 2 license][license] and allow other to modify it if they think a translation can be improved upon. You can optionally add your name as a comment (start the line with a `#`) to add some authorship to the file.

# All the languages I speak are already available, what can I do?

If you know of people who speak languages that have **NOT** been translated yet, please invite them to help the translation process, so we can make this addon (and with it, Garry's Mod itself) better for everyone.

[loc-files]: https://github.com/roelofr/GMod-ParticleMaker/tree/master/particle-maker/resource/localization
[license]: https://github.com/roelofr/GMod-ParticleMaker/tree/master/LICENSE