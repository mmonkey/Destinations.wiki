###Homes
Homes are locations that each player can set as their own private teleportation location. Destinations will calculate 
which of a player's homes is closest when a player simply uses `/home` without any arguments. If a player uses the 
command `/sethome` with no arguments, Destinations will assign the name homeX, where x is the next available home number.

|        Command       |       Arguments      |       Permission     |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `/home` `/h`         | `[name]`             | coming soon          | Teleport home. Optionally teleport to a home of the given name. |
| `/sethome`           | `[-f] [name]`        | coming soon          | Set the current location as a new home. Use the flag `-f` with to force update the given home name to a new location. |
| `/delhome`           | `[-f] <name>`        | coming soon          | Delete the home of the given name. Use flag `-f` to skip the prompt. |
| `/listhomes` `/homes` | `[page]`            | coming soon          | Show player a list of their homes. Optionally show the list's given page. |


###Warps
Warps are locations are locations that multiple players may teleport to. Public warps are available to all players on 
the server. Private warps allow the warp owner to set a which players have access.

|         Command      |       Arguments      |       Permission     |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `/warp` `/w`         | `<name>`             | coming soon          | Teleport to the warp of the given name. |
| `/setwarp`           | `<name>`             | coming soon          | Set a public warp with the given name. |
| `/delwarp`           | `<name>`             | coming soon          | Delete the warp with the given name. Only the warp owner, warp admins, or this warp editors can delete the warp. |
| `/listwarps` `/warps` | `[page]`            | coming soon          | Show player a list of all public warps and all private warps that player has access to. Optionally show the list's given page. |


###Teleportation