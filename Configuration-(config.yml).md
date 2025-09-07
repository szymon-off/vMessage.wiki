## Messages
### Chatting
- `enabled: true/false` - Whether chat messages will be annouced globally on the proxy
- `format: "%prefix% <b>%player%:</b> %message%"` - How the chat messages will look _(Placeholders supported)_
- `allow-minimessage: true/false` - Whether players will be able to use mini message tags in their messages.
- `muted-message: "<red>You are muted! You cannot send messages."` - The message to send when a muted player tries to send a message _(Placeholders supported, Mute Plugins integration)_
### Joining
- `enabled: true/false` - Whether join messages will be annouced globally on the proxy
- `format: "<dark_gray>(<green>+<dark_gray>) <gray>%player%"` - How the join messages will look _(Placeholders supported)_
### Leaving
- `enabled: true/false` - Whether leave messages will be annouced globally on the proxy
- `format: "<dark_gray>(<red>-<dark_gray>) <gray>%player%"` - How the leave messages will look _(Placeholders supported)_
### Switching servers
- `enabled: true/false` - Whether server switch messages will be annouced globally on the proxy
- `format: "<dark_gray>(<gold>•<dark_gray>) <gray>%player% <dark_gray>(<gold>%old_server%→%new_server%<dark_gray>)"` - How the server switch messages will look _(Placeholders supported)_
## Commands
### Broadcast (`/broadcast`, `/bcast`, `/bc`)
- The broadcast command broadcasts a custom message on the network.
- `enabled: true/false` - Whether the broadcast command will be registered or not
- `format: "<bold><#00ffff>Server:<reset> %message%" # Default: "<bold><#00ffff>Server:<reset> %message%"` - How the broadcast messages will look
### Message & Reply Commands (`/message`, `/msg`, `/tell`, `/whisper`, `/w` + `/reply`, `/r`)
- The message command allows players to communicate privately on the network.
- The reply command allows players to quickly reply to their last received message
- `enabled: true/false` - Whether the message command will be registered or not
- `format.sender: "<b>(<#00ffff>You </#00ffff>→ <#00ffff>%receiver%</#00ffff>): </b>%message%"` - How the private message will look for the person sending it
- `format.receiver: "<b>(<#00ffff>%sender% </#00ffff>→ <#00ffff>You</#00ffff>): </b>%message%"` - How the private message will look for the person receiving it
- `enable-reply-command: true/false` - Whether the reply command will be registered
## Custom LuckPerms meta
- You may use this to add additional luckperms meta values
- You can then use them in placeholder format like this: &custom_name& [AMPERSAND not PERCENT]
```
LuckPermsMeta
  custom_name: "meta_key" # Use: &custom_name&
  custom_name2: "meta_key2" # Use: &custom_name2&
```
- You can edit the placeholder names freely.
## Server Aliases
- You may use this to make server names present more elegantly
```
ServerAliases
  lobby1: "Lobby" # lobby1 will show up as just Lobby
  lobby2: "Lobby" # lobby2 will show up as just Lobby
```
## config.yml
```
# vMessage Plugin Configuration File
# This file must be updated to the latest version when updating the plugin
# The latest version of this file can be found here: https://github.com/szymon-off/vMessage/blob/master/src/main/resources/config.yml
# MiniMessage is supported for formatting
# Placeholders are parsed before MiniMessage so you can use them in your format
# If a placeholder is unavailable it will be replaced with an empty string
messages:
  chat:
    enabled: true
    # %player% - Player
    # %message% - Message
    # %server% - Player's Current Server
    # %prefix% - LuckPerms Prefix
    # %suffix% - LuckPerms Suffix
    format: "%prefix% <b>%player%:</b> %message%" # Default: "%prefix% <b>%player%:</b> %message%"
    # Whether to allow players to use MiniMessage in their messages
    allow-minimessage: false # Default: false
    # The message to send when a muted player tries to send a message
    # %player% - Player
    # %message% - Message
    # %server% - Player's Current Server
    # %prefix% - LuckPerms Prefix
    # %suffix% - LuckPerms Suffix
    # %reason% - Reason for muting
    # %end-date% - End date of the mute
    # %moderator% - Moderator who muted the player
    muted-message: "<red>You are muted! You cannot send messages." # Default: "<red>You are muted! You cannot send messages."
  join:
    enabled: true
    # %player% - Player
    # %server% - Player's Current Server
    # %prefix% - LuckPerms Prefix
    # %suffix% - LuckPerms Suffix
    format: "<dark_gray>(<green>+<dark_gray>) <gray>%player%" # Default: "<dark_gray>(<green>+<dark_gray>) <gray>%player%"
  leave:
    enabled: true
    # %player% - Player
    # %server% - Player's Last Server
    # %prefix% - LuckPerms Prefix
    # %suffix% - LuckPerms Suffix
    format: "<dark_gray>(<red>-<dark_gray>) <gray>%player%" # Default: "<dark_gray>(<red>-<dark_gray>) <gray>%player%"
  change:
    enabled: true
    # %player% - Player
    # %old_server% - Player's Previous Server
    # %new_server% - Player's New Server
    # %prefix% - LuckPerms Prefix
    # %suffix% - LuckPerms Suffix
    format: "<dark_gray>(<gold>•<dark_gray>) <gray>%player% <dark_gray>(<gold>%old_server%→%new_server%<dark_gray>)" # Default: "<dark_gray>(<gold>•<dark_gray>) <gray>%player% <dark_gray>(<gold>%old_server%→%new_server%<dark_gray>)"

commands:
  # This command allows you to send a message as the server
  broadcast: # /broadcast, /bcast, /bc
    enabled: true
    # %message% - Message
    format: "<bold><#00ffff>Server:<reset> %message%" # Default: "<bold><#00ffff>Server:<reset> %message%"
  message: # /message, /msg, /whisper, /w
    enabled: true
    # %sender% - Sender
    # %receiver% - Receiver
    # %message% - Message
    # %sender-server% - Sender's Current Server
    # %receiver-server% - Receiver's Current Server
    # %sender-prefix% - Sender's LuckPerms Prefix
    # %sender-suffix% - Sender's LuckPerms Suffix
    # %receiver-prefix% - Receiver's LuckPerms Prefix
    # %receiver-suffix% - Receiver's LuckPerms Suffix
    format:
      sender: "<b>(<#00ffff>You </#00ffff>→ <#00ffff>%receiver%</#00ffff>): </b>%message%" # Default: "<b>(<#00ffff>You </#00ffff>→ <#00ffff>%reciver%</#00ffff>): </b>%message%"
      # Placeholders are the same as in sender-format
      receiver: "<b>(<#00ffff>%sender% </#00ffff>→ <#00ffff>You</#00ffff>): </b>%message%" # Default: "<b>(<#00ffff>%sender% </#00ffff>→ <#00ffff>You</#00ffff>): </b>%message%"
    # Whether to allow players to use MiniMessage in their messages
    allow-minimessage: false # Default: false
    # Whether to enable the /reply command
    # It will reply to the last person who sent you a message
    enable-reply-command: true

# If you want to use additional LuckPerms meta values you can add them here
# You can then use them in placeholder format like this: &custom_name& [AMPERSAND not PERCENT]
LuckPermsMeta:
# Example:
#  custom_name: "meta_key"
#  custom_name2: "meta_key2"

# If you want to display a different name for a server you can add it here
# It will then be used in the messages above instead of the server's actual name
ServerAliases:
# Example:
#  lobby1: "Lobby"
#  lobby2: "Lobby"
```