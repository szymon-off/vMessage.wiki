How `plugins/vmessage/config.yml` is laid out and when changes to it take effect. Each section has its own page.

## Sections

| Path | Page |
|---|---|
| `messages.chat` | [Chat](Chat) |
| `messages.join`, `messages.leave`, `messages.change` | [Join, Leave and Switch Messages](Join-Leave-and-Switch-Messages) |
| `commands.message`, `commands.reply` | [Private Messages](Private-Messages) |
| `commands.broadcast` | [Broadcast](Broadcast) |
| `placeholders` | [Placeholders](Placeholders) |
| `settings` | [Settings](Settings) |
| `config-version` | below |

## Formats

Every format is a [MiniMessage](https://docs.advntr.dev/minimessage/format.html) string. Placeholders are written in dollar signs, like `$player$`; each format's own are listed on its page. LuckPerms and PlaceholderAPI placeholders work on top of those, see [Placeholders](Placeholders).

```yaml
messages:
  chat:
    format: '$prefix$ <b>$player$</b>: $message$'
```

Legacy `&` colour codes don't work in formats.

## Reload or restart

`/vmessage reload` reloads the file, server aliases, integrations and message handlers. It doesn't register or remove commands.

| Path | Takes effect |
|---|---|
| `messages.*` | on reload |
| `commands.*.enabled` | on proxy restart |
| everything else under `commands` | on reload |
| `placeholders.*` | on reload |
| `settings.check-for-updates` | on proxy restart (only checked at startup) |
| everything else under `settings` | on reload |

## `config-version`

`2.0`. Don't remove it. vMessage treats a config with a `messages` section and no `config-version` as a 1.x config, and converts it on the next start as described in [Upgrading from 1.x](Upgrading-from-1.x).
