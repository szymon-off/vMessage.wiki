Which permission each part of vMessage checks, and what happens when a player has none set. The commands, their aliases and syntax are in the [README](https://github.com/szymon-off/vMessage#commands).

The console can run every command except `/message` and `/reply`, which are player-only.

## Permissions

| Permission | Allows | Without the permission set |
|---|---|---|
| none | `/vmessage` | everyone |
| `vmessage.command.vmessage.help` | `/vmessage help` | denied |
| `vmessage.command.vmessage.reload` | `/vmessage reload` | denied |
| `vmessage.command.vmessage.fake` | `/vmessage fake` | denied |
| `vmessage.command.message` | `/message` | [`commands.message.allow-by-default`](Private-Messages#commandsmessageallow-by-default) (`true`) |
| `vmessage.command.message.reply` | `/reply` | [`commands.reply.allow-by-default`](Private-Messages#commandsreplyallow-by-default) (`true`) |
| `vmessage.command.broadcast` | `/broadcast` | [`commands.broadcast.allow-by-default`](Broadcast#commandsbroadcastallow-by-default) (`false`) |

For the last three, a permission set to true or false always beats `allow-by-default`. The `/vmessage` subcommands have no such fallback.

The silent join, leave and switch permissions are set in the config; see [`settings.silent-permissions`](Settings#settingssilent-permissions).

## `/vmessage fake`

`/vmessage fake <type> <player> [message]` sends the message the given online player would have triggered.

| Type | Needs a message |
|---|---|
| `join` | no |
| `leave` | no |
| `change` | no |
| `chat` | yes |

Only types whose `messages.<type>.enabled` is `true` are accepted.

- It ignores [`settings.silent-permissions`](Settings#settingssilent-permissions).
- `fake chat` doesn't go through the chat event, so mutes and [`messages.chat.order`](Chat#messageschatorder) don't apply to it. [`messages.chat.allow-mini-message`](Chat#messageschatallow-mini-message) still does.
- For `change`, `$old_server$` is the server the player was on before their current one, or [`settings.default-server-name`](Settings#settingsdefault-server-name) if they haven't switched since joining.
