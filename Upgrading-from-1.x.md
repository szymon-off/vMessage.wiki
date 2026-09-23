What the automatic 1.x → 2.0 conversion does with each old setting, placeholder and permission. When it runs, where the old file goes and what was removed from vMessage is in the [README](https://github.com/szymon-off/vMessage#upgrading-from-1x).

## Config keys

Keys not listed here keep their path.

| 1.x key | 2.0 key |
|---|---|
| `commands.broadcast.format` | `commands.broadcast.format.player` and `commands.broadcast.format.console` |
| `commands.message.enable-reply-command` | `commands.reply.enabled` |
| `commands.message.allow-by-default` | also copied to `commands.reply.allow-by-default` |
| `luck-perms-meta` | `placeholders.luck-perms.custom-meta` |
| `server-aliases` | `settings.server-aliases` |
| `messages.chat.muted-message` | dropped |
| `text-component-settings` | dropped |
| `backup-config` | dropped |

Settings that didn't exist in 1.x, like `messages.chat.order` and `settings.silent-permissions`, start from their defaults.

## Placeholders

In every format, `%name%` becomes `$name$` for the placeholders the format supports: `%player%`, `%sender%`, `%receiver%`, `%message%`, `%server%`, `%prefix%`, `%suffix%`, `%old_server%` and `%new_server%`. Your custom meta placeholders keep their `&name&` form. Anything else in `%percent%` signs is left alone, so PlaceholderAPI placeholders keep working.

Two formats change more than that:

| Format | 1.x | 2.0 |
|---|---|---|
| `commands.message.format.sender` | `%receiver-prefix%`, `%receiver-suffix%` | `$prefix$`, `$suffix$` |
| `commands.message.format.sender` | `%sender-prefix%`, `%sender-suffix%` | removed |
| `commands.message.format.receiver` | `%sender-prefix%`, `%sender-suffix%` | `$prefix$`, `$suffix$` |
| `commands.message.format.receiver` | `%receiver-prefix%`, `%receiver-suffix%` | removed |
| both `/message` formats | `%sender-server%`, `%receiver-server%` | `$sender_server$`, `$receiver_server$` |
| `commands.broadcast.format.console` | `%player%`, `%server%`, `%prefix%`, `%suffix%` | removed |

In `/message` formats, `$prefix$` and `$suffix$` are always the other player's, so a player's own prefix in their own copy can't be carried over. The console broadcast has no player, so its copy of the format loses the player placeholders.

## Permissions

Permissions aren't part of the config, so the conversion doesn't touch them. Update them in your permissions plugin.

| 1.x permission | 2.0 permission |
|---|---|
| `vmessage.silent.join` | `vmessage-silent.join` |
| `vmessage.silent.leave` | `vmessage-silent.leave` |
| `vmessage.silent.change` | `vmessage-silent.change` |
| `vmessage.command.help` | `vmessage.command.vmessage.help` |
| `vmessage.command.reload` | `vmessage.command.vmessage.reload` |
| `vmessage.command.fake` | `vmessage.command.vmessage.fake` |
| `vmessage.command.reply` | `vmessage.command.message.reply` |
| `vmessage.command.say` | gone, `/vmessage fake chat` needs `vmessage.command.vmessage.fake` |

`vmessage.command.message` and `vmessage.command.broadcast` are unchanged. The silent permissions can also be set back to their 1.x names with [`settings.silent-permissions`](Settings#settingssilent-permissions), but then a `vmessage.*` wildcard silences everyone who has it.
