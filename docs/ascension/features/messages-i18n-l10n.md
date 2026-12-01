import ConfigLink from '@site/src/components/ConfigLink';

# Messages internationalization and localization

Internationalization and localization (i18n/l10n) lets messages be shown in other languages. DiscordSRV supports two kinds of messages:

- [DiscordSRV's messages](#discordsrv-messages) — DiscordSRV's own messages in `messages.yaml`.
- [Game translations](#game-translations) — text from the game, including messages added by plugins, mods, and datapacks.

## DiscordSRV messages

These options are in the <ConfigLink file="config" path="messages">`messages`</ConfigLink> section:

| Option                                                                                       | Default | Description                       |
|----------------------------------------------------------------------------------------------|---------|-----------------------------------|
| <ConfigLink file="config" path="messages.default-language">`default-language`</ConfigLink>   | `en`    | The default language for discord and game translations. If left blank, the system default is used. See [Language codes](#language-codes).                                       |
| <ConfigLink file="config" path="messages.multiple">`multiple`</ConfigLink>                   | `false` | Whether to use a separate messages file for each language, selected using the player's or Discord user's language. Otherwise, the default is always used. |
| <ConfigLink file="config" path="messages.load-all-defaults">`load-all-defaults`</ConfigLink> | `true`  | Whether to load all languages included with DiscordSRV into the messages directory. Only applies when `multiple` is `true`.                |

### Language codes

Use the ISO 639-1 code of the language, such as `en`. To specify a dialect, add the ISO 3166-1 country code after an underscore or dash, such as `pt_BR` or `pt-BR`. Capitalization does not matter, so `pt_br` also works.

## Game translations

Game text is made of *translation keys*, such as `death.attack.generic`, which the game turns into text in the player's language. Plugins, mods, and datapacks add their own keys. With game translations, DiscordSRV can show that text in a language of your choice when it is sent to Discord. Game translations can also be used to show game messages in a language other than English.

English translations should be available for Vanilla translation keys, datapacks, and translation keys used by other mods. You should only need to add translation keys manually for texture packs, or if you want to use a language other than English that is not provided by the mod or datapack itself. Mod developers should include their JSON language translation files in their mod JAR so DiscordSRV can find them in the server's `mods` directory.

:::note
If a mod does not register its English translations with the server or include them in its mod files, you may need to add those keys manually.
:::

### For mod developers

DiscordSRV searches `.jar` and `.zip` archives in `game_languages` for JSON language files. On modded servers, it also searches mod JARs in the server's `mods` directory.

Put language files in the standard resource path:

`assets/<namespace>/lang/<language>.json`

For example, `assets/examplemod/lang/en_us.json`:

```json
{
  "examplemod.welcome": "Welcome!"
}
```

The language filename determines the locale. Follow the language-file format supported by your mod loader:

- [NeoForge language files](https://docs.neoforged.net/docs/resources/client/i18n/#language-files)
- [Fabric language files](https://docs.fabricmc.net/develop/text-and-translations#translatable-text-components)

### Adding custom translations

1. Create a folder named `game_languages` in DiscordSRV's folder.
2. Add one file per language, named after the locale, for example `de_de.json` or `pt-BR.lang`.
3. Run `/discordsrv reload translation` or restart the server.

The filename determines the locale, so `de_de.json`, `de-DE.json`, and `de_DE.json` all work. Files must end in `.json` or `.lang`; other file types are ignored. If a file cannot be read, it is skipped while the other files continue to load.

You can use Minecraft's own language files, available from [mcasset.cloud](https://mcasset.cloud/latest/assets/minecraft/lang). Choose the file for your Minecraft version. These files do not include keys added by plugins, mods, and datapacks, so add those translations separately.

Translations added to `game_languages` take precedence over matching translations provided by the server.

### File formats

A `.json` file contains one object, with translation keys as property names and translated text as values:

```json
{
  "death.attack.generic": "%1$s died",
  "my_plugin.welcome": "Welcome, %s!"
}
```

A `.lang` file contains one `key=value` pair per line:

```text
death.attack.generic=%1$s died
my_plugin.welcome=Welcome, %s!
```

Values can use Minecraft-style placeholders: `%s` for the next value, `%1$s` for a specific value (counting from 1), and `%%` for a percent sign.
