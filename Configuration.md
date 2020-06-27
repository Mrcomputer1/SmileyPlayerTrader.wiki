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

# Database
database:
  type: sqlite # Database Type (supported values are "sqlite" and "mysql")
  file: database.db # Name of database file (sqlite only)
  prefix: spt # _ is not added by default (sqlite and mysql) - do not change once set
#  host: localhost # Host of database (mysql only)
#  port: 3306 # Port number of database (mysql only)
#  name: sptdatabase # Name of database (mysql only)
#  username: root # Username of database user (mysql only)
#  password: "" # Password of database user (mysql only)

# Check for updates
checkForUpdates: true

# Enables/Disables the GUI Manager
useGuiManager: true

# Automatically toggle off while in combat
autoCombatLock:
  enabled: true # Enables/Disables auto combat toggling
  combatLockLength: 30 # Combat lock length (in seconds)
  neverShowNotice: false # Enables/Disables the toggle notice (if this is false, the players can choose for themselves)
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

## `database`
**Type:** `configuration section`

Database settings

### `type`
**Type:** `string`

**Valid Options:** `sqlite` and `mysql`

The database you wish to use

### `file`
**Type:**: `string`

**Database System:** SQLite only

The name of the database file. Stored in the plugin directory.

### `prefix`
**Type:** `string`

**Database System:** SQLite and MySQL

Change the database table prefix. Do not change once set or all products will disappear until changed back.

### `host`
**Type:** `string`

**Database System:** MySQL only

The domain/IP of the database server.

### `port`
**Type:** `string`

**Database System:** MySQL only

The port of the database server.

### `name`
**Type:** `string`

**Database System:** MySQL only

The name of the database.

### `username`
**Type:** `string`

**Database System:** MySQL only

The username to access the database server.

### `password`
**Type:** `string`

**Database System:** MySQL only

The password to access the database server.

## `checkForUpdates`
**Type:** `boolean`

Should the plugin check for updates?

## `useGuiManager`
**Type:** `boolean`

Enables/disables the GUI product manager

## `autoCombatLock`
**Type:** `configuration section`

Settings relating to the auto combat lock system.

### `enabled`
**Type:** `boolean`

Enables/disables auto combat locking

### `combatLockLength`
**Type:** `int`

Controls how many seconds you are locked for.

### `neverShowNotice`
**Type:** `boolean`

Should the notice informing the player that combat locking was enabled and how to disable it early be shown? This message is only shown to the player once.

# `languages/`
This folder contains all the translations for the plugin. The translation files are JSON files. They contain a key (the English version of the text contained in the code) and a value (the translated text).

**NOTE: DO NOT EDIT EXISTING TRANSLATION FILES TO CUSTOMIZE THE TEXT FOR YOUR SERVER! COPY THE TRANSLATION FILE, SET IT IN THE CONFIGURATION FILE AND CHANGE THE VALUES IN THE COPY.**

## `en_us.json`
This is the English texts of the plugin. This file is _not_ used to change the text in the program and is used as a template for custom languages or new translations.