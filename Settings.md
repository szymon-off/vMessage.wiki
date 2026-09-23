Everything under `settings` in `plugins/vmessage/config.yml`: server names, silent permissions and the update check.

These are the defaults:

```yaml
settings:
  default-server-name: Unknown
  server-aliases:
    lobby: Lobby
    lobby1: Lobby
    lobby2: Lobby
  silent-permissions:
    join: vmessage-silent.join
    leave: vmessage-silent.leave
    change: vmessage-silent.change
  legacy-color-codes: NOT SUPPORTED
  check-for-updates: true
```

## `settings.default-server-name`

`Unknown` by default. Used for `$server$`, `$old_server$` and the other server placeholders only when vMessage can't tell which server a player is on. Applies on `/vmessage reload`.

## `settings.server-aliases`

Maps a server's name in `velocity.toml` to the text shown to players in every server placeholder. A server that isn't listed shows its `velocity.toml` name. The three defaults are examples; replace them with your own servers:

```yaml
settings:
  server-aliases:
    lobby1: Lobby
    survival: Survival
```

Applies on `/vmessage reload`, including removed entries.

## `settings.silent-permissions`

Players who have one of these permissions don't trigger the matching message. Applies on `/vmessage reload`.

| Key | Default permission | Suppresses |
|---|---|---|
| `settings.silent-permissions.join` | `vmessage-silent.join` | [join message](Join-Leave-and-Switch-Messages#messagesjoin) |
| `settings.silent-permissions.leave` | `vmessage-silent.leave` | [leave message](Join-Leave-and-Switch-Messages#messagesleave) |
| `settings.silent-permissions.change` | `vmessage-silent.change` | [server switch message](Join-Leave-and-Switch-Messages#messageschange) |

The default prefix is `vmessage-silent` and not `vmessage` so that a `vmessage.*` wildcard doesn't silence everyone. If you change the names, keep them outside `vmessage.*` for the same reason.

`/vmessage fake` ignores these permissions.

## `settings.legacy-color-codes`

Not a setting. vMessage 2.0 doesn't support legacy `&` colour codes, and this key is only there to say so; its value is ignored. Formats are MiniMessage only.

## `settings.check-for-updates`

`true` by default. At startup, vMessage asks the Modrinth API for the latest release and logs a line if you're behind. Only checked at startup. Dev builds never check.
