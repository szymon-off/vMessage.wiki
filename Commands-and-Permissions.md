vMessage provides several administrative commands for advanced usage and configuration:

# Commands
## Say
- `/vmessage say <player> <message>`  
  Sends a message as the specified player across the network.  
  **Permission:** `vmessage.command.say`

## Reload
- `/vmessage reload`  
  Reloads the plugin configuration without restarting the proxy.  
  **Permission:** `vmessage.command.reload`

## Help
- `/vmessage help`  
  Displays the help message with available commands.  
  **Permission:** `vmessage.command.help`

## Broadcast
- `/broadcast <message>`  
  Broadcasts a custom message on the network.  
  **Permission**: `vmessage.command.broadcast`  
  **Aliases**: `/bc`, `/bcast`, `/alert`, `/announce`

# Silent Permissions
- `vmessage.silent.join` - Prevents the join messages from being announced for the player's join
- `vmessage.silent.leave` - Prevents the leave messsages from being announced for the player's leave
- `vmessage.silent.change` - Prevents the change server messages from being announced for the player's server switches