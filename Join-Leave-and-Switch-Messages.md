Everything under `messages.join`, `messages.leave` and `messages.change` in `plugins/vmessage/config.yml`: the messages everyone on the network sees when a player joins, leaves or switches servers.

These are the defaults:

```yaml
messages:
  join:
    enabled: true
    format: <dark_gray>(<green>+<dark_gray>) <gray>$player$
  leave:
    enabled: true
    format: <dark_gray>(<red>-<dark_gray>) <gray>$player$
  change:
    enabled: true
    format: <dark_gray>(<gold>•<dark_gray>) <gray>$player$ <dark_gray>(<gold>$old_server$→$new_server$<dark_gray>)
```

All three `enabled` and `format` keys apply on `/vmessage reload`.

Players with the matching permission from [`settings.silent-permissions`](Settings#settingssilent-permissions) don't trigger these messages. `/vmessage fake` ignores those permissions and always sends.

In every format below, `$prefix$`, `$suffix$`, your `&meta&` placeholders and PlaceholderAPI placeholders also work, resolved for the player the message is about. See [Placeholders](Placeholders).

## `messages.join`

Sent when a player connects to their first server after logging in to the proxy.

| Placeholder | Replaced with |
|---|---|
| `$player$` | the player's username |
| `$server$` | the server they joined, through [`settings.server-aliases`](Settings#settingsserver-aliases) |

## `messages.leave`

Sent when a player disconnects from the proxy. Players who never reached a backend server don't trigger it, since they never triggered a join message either.

| Placeholder | Replaced with |
|---|---|
| `$player$` | the player's username |
| `$server$` | the server they were on when they left, through [`settings.server-aliases`](Settings#settingsserver-aliases) |

## `messages.change`

Sent when a player moves from one backend server to another.

| Placeholder | Replaced with |
|---|---|
| `$player$` | the player's username |
| `$old_server$` | the server they came from, through [`settings.server-aliases`](Settings#settingsserver-aliases) |
| `$new_server$` | the server they moved to, through [`settings.server-aliases`](Settings#settingsserver-aliases) |
