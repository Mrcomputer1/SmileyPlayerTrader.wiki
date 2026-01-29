**Note: This page is only really useful if you are one of the core developers of SmileyPlayerTrader (Mrcomputer1 and Semisol).**

1. Commit changes to `master` branch or merge a pull request into `master` with the commits.
2. Set the version number and remove `-SNAPSHOT` in `pom.xml`
3. Create a release on GitHub in the way specified [here](#github-release).
4. Re-add `-SNAPSHOT` to the version number in `pom.xml`.
5. Lock the previous release discussion in the GitHub discussions section.
6. Add the supported versions as labels to the current release's discussion.
7. Upload the release to BukkitDev in the way specified [here](#bukkitdev-release).
8. If you are Mrcomputer1, upload the release to SpigotMC in the way specified [here](#spigotmc-release), or if you are not Mrcomputer1, message him on Discord.
9. Upload the release to Modrinth in the way specified [here](#modrinth-release).
10. Update `versions.json` in the `gh-pages` branch. For translation-only updates, see [here](#translation-only-update-json).
11. Update `bugs.json` in the `gh-pages` branch, for the bug fixed version (if applicable) and the new version.
12. Post in `#releases` and, optionally, `#announcements` on Discord in the way specified [here](#discord-release).
13. If any I18N string changes were made, update the localization section on BukkitDev.
14. Update any wiki pages that might have become outdated.
15. Once the BukkitDev update is approved, react :bukkit: on the release message on Discord.

# GitHub Release
| Setting | Value |
|---------|-------|
| Tag: | v[version number] |
| Title: | Smiley Player Trader Release [version number] |
| Create a discussion for this release: | Yes |

Upload the JAR to the release.

## GitHub Change Log Format
```markdown
# Change Log
* a change (#123)
* another change


<!-- Below for normal updates only -->
**Note: We recommend backing up your SPT database and configuration file, just in case. While it is unlikely something will go wrong, it is always a good idea to have backup.**
<!-- Below for database changing updates only -->
**Note: We recommend backing up your SPT database and configuration file, just in case. This version makes changes to the structure of the SPT database, if something unexpected, such as a power outage or server crash occurs, the database could be left in an inconsistent or corrupted state.**

<!-- Only include this section when the configuration file has changed. -->
# Updating Config
_Don't forget to make a backup of your config!_
**Option 1:** Look at the reference [config.yml](src/main/resources/config.yml) and set the settings you want in your config.yml.
**Option 2:** Rename your config.yml and restart/reload your server and then re-apply your settings to the new config.yml and restart/reload the server again to apply them.
```

# BukkitDev Release
| Setting | Value |
|---------|-------|
| Display Name: | Smiley Player Trader Version [version number] |
| Release Type: | Release |
| Supported Bukkit Versions: | The Minecraft versions supported by the plugin. |

## BukkitDev Change Log
```html
<h2>Change Log</h2>
<ul>
<li>a change (<a href="https://github.com/Mrcomputer1/SmileyPlayerTrader/issues/123">#123</a>)</li>
<li>another change</li>
</ul>

<!-- Below for normal updates only -->
<strong>Note: We recommend backing up your SPT database and configuration file, just in case. While it is unlikely something will go wrong, it is always a good idea to have backup.</strong>
<!-- Below for database changing updates only -->
<strong>Note: We recommend backing up your SPT database and configuration file, just in case. This version makes changes to the structure of the SPT database, if something unexpected, such as a power outage or server crash occurs, the database could be left in an inconsistent or corrupted state.</strong>

<!-- Only include this section when the configuration file has changed. -->
<em>Don't forget to make a backup of your config!</em>
<h2><strong>Updating Config</strong></h2>
<p><strong>Option 1:&nbsp;</strong>Look at the reference <a href="https://github.com/Mrcomputer1/SmileyPlayerTrader/blob/v[version number]/src/main/resources/config.yml" rel="nofollow">config.yml</a> and set the settings you want in your config.yml.</p>
<p><strong>Option 2:&nbsp;</strong>Rename your config.yml and restart/reload your server and then re-apply your settings to the new config.yml and restart/reload the server again to apply them.</p>
```

# SpigotMC Release
| Setting | Value |
|---------|-------|
| Version String: | [version number] |
| Update Title: | Smiley Player Trader Version [version number] |

## SpigotMC Change Log
```bbcode
[SIZE=6][B]Change Log[/B][/SIZE]
[LIST]
[*]a change ([URL='https://github.com/Mrcomputer1/SmileyPlayerTrader/blob/[version number]/issues/123']#123[/URL]
[*]another change
[/LIST]

<!-- Below for normal updates only -->
[B]Note: We recommend backing up your SPT database and configuration file, just in case. While it is unlikely something will go wrong, it is always a good idea to have backup.[/B]
<!-- Below for database changing updates only -->
[B]Note: We recommend backing up your SPT database and configuration file, just in case. This version makes changes to the structure of the SPT database, if something unexpected, such as a power outage or server crash occurs, the database could be left in an inconsistent or corrupted state.[/B]

[SIZE=6][B]Updating Config[/B][/SIZE]
[I]Don't forget to make a backup of your config![/I]
[B]Option 1:[/B] Look at the reference [URL='https://github.com/Mrcomputer1/SmileyPlayerTrader/blob/v[version number]/src/main/resources/config.yml']config.yml[/URL] and set the settings you want in your config.yml.
[B]Option 2:[/B] Rename your config.yml and restart/reload your server and then re-apply your settings to the new config.yml and restart/reload the server again to apply them.
```

# Modrinth Release
| Setting | Value |
|---------|-------|
| Display Name: | Smiley Player Trader Version [version number] |
| Release Channel: | Release |
| Version number: | [version number] |
| Minecraft versions: | The Minecraft versions supported by the plugin. |
| Loaders: | Bukkit, Spigot, Paper, Purpur |
| Featured: | false |

## Modrinth Change Log
```markdown
# Change Log
* a change (#123)
* another change


<!-- Below for normal updates only -->
**Note: We recommend backing up your SPT database and configuration file, just in case. While it is unlikely something will go wrong, it is always a good idea to have backup.**
<!-- Below for database changing updates only -->
**Note: We recommend backing up your SPT database and configuration file, just in case. This version makes changes to the structure of the SPT database, if something unexpected, such as a power outage or server crash occurs, the database could be left in an inconsistent or corrupted state.**

<!-- Only include this section when the configuration file has changed. -->
# Updating Config
_Don't forget to make a backup of your config!_

**Option 1:** Look at the reference [config.yml](https://github.com/Mrcomputer1/SmileyPlayerTrader/blob/v[version number]/src/main/resources/config.yml) and set the settings you want in your config.yml.

**Option 2:** Rename your config.yml and restart/reload your server and then re-apply your settings to the new config.yml and restart/reload the server again to apply them.
```

# Discord Release

## `#releases`
```markdown
<@&857206272105250828>

[a message]

**Full Change Log:** <https://github.com/Mrcomputer1/SmileyPlayerTrader/releases/tag/v[version number]>
**Download:** <https://github.com/Mrcomputer1/SmileyPlayerTrader/releases/download/v[version number]/SmileyPlayerTrader-[version number].jar>
```

## `#announcements` (only for new Minecraft versions, major bugs (such as, duplication glitches and item loss bugs) and larger new features)
```markdown
<@&857206120099479562> [a message]
```

# Translation-only Update JSON
```json
"_languageOverrides": {
  "(old version)": {
    "languages": [
      "(language code)"
    ]
  }
}
```