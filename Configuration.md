Configuration can be found here `/config/destinations/Destination.conf`. Any of Destination's features are easy to 
toggle on or off, by setting `enabled` to false.

##Homes
Configuration for homes can be found under "HomeSettings".

|         Node         |         Type         |        Default       |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| enabled              | true/false           | true                 | Enable or Disable Home related commands. |
| maxHomes             | number               | 0                    | Maximum number of homes a player can have. O is unlimited. |


##Warps
Configuration for warps can be found under "WarpSettings".

|         Node         |         Type         |        Default       |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| enabled              | true/false           | true                 | Enable or Disable Warp related commands. |


##Teleportation
Configuration for teleports can be found under "TeleportSettings".

|         Node         |         Type         |        Default       |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| enabled              | true/false           | true                 | Enable or Disable Teleportation related commands. |
| requestsExpireAfter  | number               | 20                   | Number of seconds before a call requests expires. |


##Backs
Configuration for backs can be found under "BackSettings".

|         Node         |         Type         |        Default       |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| enabled              | true/false           | true                 | Enable or Disable the back command. |
| saveOnDeath          | true/false           | true                 | Allow players to use the back command to go to their death location. |


##Database
Configuration for database can be found under "DatabaseSettings".

|         Node         |         Type         |        Default       |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| webserver            | true/false           | false                | Allow the built-in H2 webserver to run on port 8082. Mostly use for diagnosing issues. |


##Other
Configuration for other settings can be found at the bottom of the configuration file.

|         Node         |         Type         |        Default       |      Description     |
| -------------------- | -------------------- | -------------------- | -------------------- |
| databaseVersion      | N/A                  | N/A                  | This setting is used by Destinations to know which database version it is using. This information is used for upgrading purposes. |
| maxHomes             | N/A                  | N/A                  | This setting is used by Destinations to know which config version it is using. This information is used for upgrading purposes. |
