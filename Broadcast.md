Everything under `commands.broadcast` in `plugins/vmessage/config.yml`: `/broadcast`, which sends a message to every player on the network. The aliases and permission are in the [README](https://github.com/szymon-off/vMessage#commands).

These are the defaults:

```yaml
commands:
  broadcast:
    enabled: true
    format:
      player: '<b><#00ffff>$player$</b>: <reset>$message$'
      console: '<b><#00ffff>Console</b>: <reset>$message$'
    allow-mini-message: true
    allow-by-default: false
```

## `commands.broadcast.enabled`

`true` by default. Needs a proxy restart, not `/vmessage reload`.

## `commands.broadcast.format`

Which format is used depends on who runs the command.

### `commands.broadcast.format.player`

| Placeholder | Replaced with |
|---|---|
| `$player$` | the sender's username |
| `$server$` | the sender's server, through [`settings.server-aliases`](Settings#settingsserver-aliases) |
| `$message$` | what the sender typed |

`$prefix$`, `$suffix$`, your `&meta&` placeholders and PlaceholderAPI placeholders also work, resolved for the sender. See [Placeholders](Placeholders).

### `commands.broadcast.format.console`

| Placeholder | Replaced with |
|---|---|
| `$message$` | what was typed |

No other placeholders work here, including LuckPerms and PlaceholderAPI, since there's no player to resolve them for.

## `commands.broadcast.allow-mini-message`

`true` by default, unlike chat and `/message`, so broadcasts can use colours and formatting. With `false`, MiniMessage tags are escaped and shown as text. Legacy `§` colour codes and control characters are always stripped.

## `commands.broadcast.allow-by-default`

`false` by default. Whether players without an explicit `vmessage.command.broadcast` permission can use `/broadcast`. A permission set to true or false always beats it. Applies on `/vmessage reload`.
