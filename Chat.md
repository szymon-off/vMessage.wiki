Everything under `messages.chat` in `plugins/vmessage/config.yml`: whether vMessage sends chat to the whole network, what it looks like, and when it runs relative to other plugins.

Chat needs [SignedVelocity](https://modrinth.com/plugin/signedvelocity) on the proxy and every backend (see the [README](https://github.com/szymon-off/vMessage#requirements)). Without it, chat is unreliable, and vMessage warns about it at startup.

These are the defaults:

```yaml
messages:
  chat:
    enabled: true
    order: LAST
    format: '$prefix$ <b>$player$</b>: $message$'
    allow-mini-message: false
```

## `messages.chat.enabled`

`true` by default. With `false`, vMessage leaves chat alone and each backend handles it as usual. Applies on `/vmessage reload`.

## `messages.chat.order`

When vMessage handles the chat event, relative to other proxy plugins. Applies on `/vmessage reload`.

| Value | Runs |
|---|---|
| `FIRST` | before everything else |
| `EARLY` | |
| `NORMAL` | |
| `LATE` | |
| `LAST` | after everything else (default) |

vMessage skips any message another plugin has already denied, which is how a proxy-side mute stops chat. Keep your punishment plugin ahead of vMessage; with `LAST` that's normally the case. More on mutes in the [README](https://github.com/szymon-off/vMessage#muted-players).

An unknown value logs a warning and falls back to `LAST`. `CUSTOM` is the exception: Velocity accepts it, so there's no warning, but vMessage then never handles chat at all.

## `messages.chat.format`

A MiniMessage string. Placeholders:

| Placeholder | Replaced with |
|---|---|
| `$player$` | the sender's username |
| `$server$` | the sender's server, through [`settings.server-aliases`](Settings#settingsserver-aliases) |
| `$message$` | what the player typed |

`$prefix$`, `$suffix$`, your `&meta&` placeholders and PlaceholderAPI placeholders also work here, resolved for the sender. See [Placeholders](Placeholders).

`$message$` is filled in last, so a player typing `$server$` or `%player_name%` into chat gets that text shown as-is.

## `messages.chat.allow-mini-message`

`false` by default. With `false`, MiniMessage tags that players type are escaped and shown as text. With `true`, they're rendered, so players can colour their messages and also break your format.

Either way, legacy `§` colour codes and control characters are always stripped from what players type.
