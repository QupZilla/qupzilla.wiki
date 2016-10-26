# Spell Check

Spell checking is available in QupZilla starting from 2.1 version when built with QtWebEngine 5.8. Currently, it supports only basic functionality and also needs custom format of dictionaries.

## Dictionaries
Dictionaries needs to be in special format that uses Chromium, with suffix `.bdic`. QtWebEngine 5.8 comes with utility to convert Hunspell dictionaries (`.dic`) to this format.

    qwebengine_convert_dict /path/to/hunspell/dict.dic /output/path/to/created.bdic

Created bdic dictionaries then needs to be moved to one of the directories shown in the Preferences.

## Missing features
Currently, as of QtWebEngine 5.8, following useful features are missing:

* use more than one language
* add words to custom dictionary
* change paths from which dictionaries are loaded