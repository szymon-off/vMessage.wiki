Everything under `placeholders` in `plugins/vmessage/config.yml`: the LuckPerms and PlaceholderAPI placeholders you can use on top of each format's own. Each format's own placeholders are listed on its page: [Chat](Chat), [Join, Leave and Switch Messages](Join-Leave-and-Switch-Messages), [Private Messages](Private-Messages), [Broadcast](Broadcast).

These are the defaults:

```yaml
placeholders:
  luck-perms:
    enabled: true
    custom-meta:
      custom1: meta_key1
      custom2: meta_key2
  placeholder-api:
    enabled: true
    bridge-timeout: 500
```

A format is filled in this order: its own placeholders, then LuckPerms, then PlaceholderAPI, then `$message$`. Because of that, a LuckPerms prefix that contains a PlaceholderAPI placeholder gets that placeholder resolved too, and nothing a player types is ever treated as a placeholder.

Both integrations are loaded only if their plugin is installed on the proxy *and* their `enabled` is `true`. Everything on this page applies on `/vmessage reload`.

## `placeholders.luck-perms`

Needs [LuckPerms](https://luckperms.net) on the proxy.

### `placeholders.luck-perms.enabled`

`true` by default. Gives you these, resolved from the player's LuckPerms meta:

| Placeholder | Replaced with |
|---|---|
| `$prefix$` | the player's prefix, or nothing if they have none |
| `$suffix$` | the player's suffix, or nothing if they have none |

### `placeholders.luck-perms.custom-meta`

Any other meta value has to be listed here before you can use it. Each entry maps a placeholder name to a LuckPerms meta key:

| Entry | Placeholder | Resolves to |
|---|---|---|
| `custom1: meta_key1` | `&custom1&` | the player's `meta_key1` meta |
| `custom2: meta_key2` | `&custom2&` | the player's `meta_key2` meta |

The names are yours to pick; `custom1` and `custom2` are only examples. A player without that meta gets nothing in its place.

## `placeholders.placeholder-api`

Needs [PAPIProxyBridge](https://modrinth.com/plugin/papiproxybridge). The placeholders are resolved by the backend server the player is on, so the rest of the setup (PlaceholderAPI and its expansions on the backends) follows PAPIProxyBridge's own instructions.

### `placeholders.placeholder-api.enabled`

`true` by default. Lets any format use PlaceholderAPI placeholders like `%player_name%`, resolved for the player the format is about.

### `placeholders.placeholder-api.bridge-timeout`

`500` by default, in milliseconds. How long each message waits for the backend to answer. If it doesn't answer in time, the PlaceholderAPI placeholders are left as typed and a warning is logged.
