# config.yml
This is the main configuration file of the plugin.

```yaml
# A list of worlds where you cannot trade with players.
disabledWorlds: []

# A list of sources for products
stockLocations:
  - inventory
  - enderchest

# Automatically thank a player for a purchase
autoThanks: true

# Selected language (see the languages folder for a list of languages (or make your own inside that folder)
currentLanguage: en_us

# Check for updates
checkForUpdates: true
```

## `disabledWorlds`
**Type:** `string list`

This is a list of worlds where players cannot trade.

## `stockLocations`
**Type:** `string list`

**Valid Options:** `inventory` and `enderchest`

A list of locations where the plugin should look for the items the player is selling.

## `autoThanks`
**Type:** `boolean`

Should the plugin automatically make the player say thanks in chat?

## `currentLanguage`
**Type:** `string`

The name of the language you want to use. See the `languages` directory for a list of languages.

## `checkForUpdates`
**Type:** `boolean`

Should the plugin check for updates?

# `languages/`
This folder contains all the translations for the plugin. The translation files are JSON files. They contain a key (the English version of the text contained in the code) and a value (the translated text).

**NOTE: DO NOT EDIT EXISTING TRANSLATION FILES TO CUSTOMIZE THE TEXT FOR YOUR SERVER! COPY THE TRANSLATION FILE, SET IT IN THE CONFIGURATION FILE AND CHANGE THE VALUES IN THE COPY.**

## `en_us.json`
This is the English texts of the plugin. This file is _not_ used to change the text in the program and is used as a template for custom languages or new translations.