## Back
Teleport to your previous location.

|        Command       |       Arguments      |       Permission     |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `/back` `/b`         | n/a                  | destinations.back    | Teleport to your last position. |


## Bed
Teleport to your last used bed. If that bed has been removed, or is occupied, teleport to the bed used prior to that, etc...

|        Command       |       Arguments      |       Permission     |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `/bed`               | n/a                  | destinations.bed     | Teleport to an available bed that you have previously slept in. |


## Home
Homes are locations that each player can set as their own private location. Destinations will calculate 
which of a player's homes is closest when a player simply uses `/home` without any arguments. If a player uses the 
command `/sethome` with no arguments, Destinations will assign the name "homeX", where x is the next available home number.

|        Command           |       Arguments      |       Permission         |      Description     |
| ------------------------ | -------------------- | ------------------------ | -------------------- |
| `/home` `/h`             | `[name]`             | destinations.home.use    | Teleport home. Optionally teleport to a home of the given name. |
| `/sethome` `/addhome`    | `[-f] [name]`        | destinations.home.create | Set the current location as a new home. Use the flag `-f` with to force update the given home name to a new location. |
| `/delhome` `/removehome` | `[-c] [-f] <name>`   | destinations.home.remove | Delete the home of the given name. Use flag `-f` to skip the prompt. |
| `/homes` `/listhomes`    | n/a                  | destinations.home.use    | Show player a list of their homes. Optionally show the list's given page. |


## Jump
Teleport to where you are looking.

|        Command       |       Arguments      |       Permission     |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `/jump` `/j`         | n/a                  | destinations.jump    | Teleport to where you are looking. |


## Spawn
Manage and teleport to the spawn location for a world.

|        Command       |       Arguments      |       Permission             |      Description     |
| -------------------- | -------------------- | ---------------------------- | -------------------- |
| `/setspawn`          | n/a                  | destinations.spawn.create    | Sets the current worlds spawn to this location. |
| `/spawn` `/s`        | n/a                  | destinations.spawn.use       | Teleports the player to the spawn location of their current world. |


## Teleportation
Teleport from player to player.

|         Command               |       Arguments      |       Permission         |      Description     |
| ----------------------------- | -------------------- | ------------------------ | -------------------- |
| `/call` `/tpa`                | `<player>`           | destinations.tpa         | Request a player to teleport you to their current location. |
| `/bring` `/tpaccept` `/tpyes` | `[player]`           | destinations.tpa         | Teleports a player that has issued a call request to your current location. |
| `/grab` `/tphere`             | `<player>`           | destinations.tphere      | Teleports a player to your current location. |


## Top
Teleport the player to the highest block at current location.

|        Command       |       Arguments      |       Permission     |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `/top` `/t`          | n/a                  | destinations.top     | Teleport the player to the highest block at current location. |


## Warp
Warps are locations are locations that multiple players may teleport to. Public warps are available to all players on 
the server. Private warps allow the warp owner to set a which players have access.

|         Command          |       Arguments      |       Permission         |      Description     |
| ------------------------ | -------------------- | ------------------------ | -------------------- |
| `/warp` `/w`             | `<name>`             | destinations.warp.use    | Teleport to the warp of the given name. |
| `/setwarp` `/addwarp`    | `<name>`             | destinations.warp.create | Set a public warp with the given name. |
| `/delwarp` `/removewarp` | `[-c] [-f] <name>`   | destinations.warp.remove | Delete the warp with the given name. Only the warp owner, warp admins, or this warp editors can delete the warp. Use flag `-f` to skip the prompt. |
| `/warps` `/listwarps`    | n/a                  | destinations.warp.use    | Show player a list of all public warps and all private warps that player has access to. Optionally show the list's given page. |
