In the Set Cost menu, the is an option to select the price item from a menu (configuration option [`priceSelectorMenu`](https://github.com/Mrcomputer1/SmileyPlayerTrader/wiki/Configuration#priceselectormenu)), as well as a bar to quickly select an item (configuration option [`priceQuickSelection`](https://github.com/Mrcomputer1/SmileyPlayerTrader/wiki/Configuration#pricequickselection)). Server administrators can customise and extend these with custom items. These custom items can be created manually in the configuration file (using a Bukkit `ItemMeta`, which can be difficult as the serialisation format is not documented well/at all) or retrieved from another plugin you have installed.

# Supported Plugins
**NOTE: Known Working Versions indicates versions that the integration is known to work on, but it could work on newer or older versions as well.**

| Plugin | ID in Config | Known Working Versions | Notes |
|--------|--------------|------------------------|-------|
| Nexo | `nexo` |  _Untested_ | |
| ValhallaMMO | `valhallammo` | 1.21.8, 1.21.9 | |

\* Confirmed working by community member - you can report that a version works via a GitHub Discussion or Discord.

# Support Policy
1. Integrations with plugins that provide items are added on request, provided support for the plugin can easily be added (for example, has a simple to use API available from a Maven repository). - Create a [Discussion on GitHub](https://github.com/Mrcomputer1/SmileyPlayerTrader/discussions/new?category=ideas) or [ask on Discord](https://discord.gg/SdM6f7U) to request.
2. Integration with these plugins are not routinely tested and may never have been tested at all (for example, in the case of paid plugins). - You can report bugs on [GitHub](https://github.com/Mrcomputer1/SmileyPlayerTrader/issues/new?template=bug-report.md) or via Discord.
3. An integration may be removed if it is causing issues for the core plugin.

# Usage Details
## [Nexo](https://nexomc.com/) (`nexo`)
```yaml
- is: nexo
  id: item_id_here
```

## [ValhallaMMO](https://www.spigotmc.org/resources/valhallammo-1-19-1-21-8.94921/) (`valhallammo`)
```yaml
- is: valhallammo
  id: item_id_here
```