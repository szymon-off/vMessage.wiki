Everything under `commands.message` and `commands.reply` in `plugins/vmessage/config.yml`: `/message` and `/reply`, which work between players on different servers. The aliases and permissions are in the [README](https://github.com/szymon-off/vMessage#commands).

Only players can use them; the console gets an error.

These are the defaults:

```yaml
commands:
  message:
    enabled: true
    format:
      sender: '(<b><#00ffff>You</b> → <b><#00ffff>$receiver$</b>): $message$'
      receiver: '(<b><#00ffff>$sender$</b> → <b><#00ffff>You</b>): $message$'
    allow-mini-message: false
    allow-by-default: true
  reply:
    enabled: true
    allow-by-default: true
```

## `commands.message.enabled`

`true` by default. Needs a proxy restart, not `/vmessage reload`. With `false`, `/reply` isn't registered either, whatever `commands.reply.enabled` says.

## `commands.message.format`

Two formats, one per side of the conversation:

| Key | Who sees it |
|---|---|
| `commands.message.format.sender` | the player who sent the message |
| `commands.message.format.receiver` | the player who received it |

Both accept the same placeholders:

| Placeholder | Replaced with |
|---|---|
| `$sender$` | the sender's username |
| `$receiver$` | the receiver's username |
| `$message$` | what the sender typed |
| `$sender_server$` | the sender's server, through [`settings.server-aliases`](Settings#settingsserver-aliases) |
| `$receiver_server$` | the receiver's server, through [`settings.server-aliases`](Settings#settingsserver-aliases) |

`$prefix$`, `$suffix$`, your `&meta&` placeholders and PlaceholderAPI placeholders also work, but they're resolved for the *other* player: in `format.sender` they're the receiver's, in `format.receiver` they're the sender's. That includes PlaceholderAPI placeholders like `%player_name%`. See [Placeholders](Placeholders).

`/reply` uses these same two formats.

## `commands.message.allow-mini-message`

`false` by default. With `false`, MiniMessage tags that players type are escaped and shown as text. `/reply` follows this setting too. Legacy `§` colour codes and control characters are always stripped.

## `commands.message.allow-by-default`

`true` by default. Whether players without an explicit `vmessage.command.message` permission can use `/message`. A permission set to true or false always beats it. Applies on `/vmessage reload`.

## `commands.reply.enabled`

`true` by default. Needs a proxy restart, and only matters while `commands.message.enabled` is `true`.

`/reply` sends to the other player in your latest conversation, whether you sent the last message or received it. The target is cleared when either player leaves the proxy.

## `commands.reply.allow-by-default`

`true` by default. Same as `commands.message.allow-by-default`, for the `vmessage.command.message.reply` permission.

A muted player can still use `/message` and `/reply`, because they're commands, not chat. The [README](https://github.com/szymon-off/vMessage#muted-players) lists the aliases to block in your punishment plugin.
