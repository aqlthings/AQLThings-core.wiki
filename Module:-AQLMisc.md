Bundle of small miscellaneous features and commands.

## Commands ##
`/updatelist`: Update the display name of players in the player list (TAB)

`/pweather`: Set the weather for a specific player or clear it for everyone (permission: `aqlthings.pweather`).

`/summonarea`: Summon entities at random positions in a radius around a point.

`/pinfo` (requires client-side modifications): Display player client's informations (permission: `aqlthings.pinfo`).

`/brouillard` (requires client-side modifications): Enable fog for player (permission: `aqlthings.brouillard`).

## Features ##
Here are some features that can be enabled by setting the configuration option.

### `players.setPlayerListName` ###
When enabled this will update the player list (TAB) name of the player with it's rank on server connection.

### `food.disableVisitors` ###
When enabled players with the `aqlthings.visiteur` permissions won't loose food.

### `door.preventBreaking` ###
When enabled no entities other than players will be able to destroy doors (even in hard difficulty).

### `food.preventSuicideRegen` ###
When enabled if a player had less than 6 food, it will respawn with 6 food. This prevents the players from killing themselves to regen food.

### `death.dropHeadChance` ###
If set to a number higher than 0, if a player gets killed, there is a chance of 1/N to drop the player head on death.

### `death.messageRadius` ###
If set to a non-negative number only player within the chosen radius (and staff with the `aqlthings.warning.aqlmisc` permission) will see the death message.

### Premium players ###
If a player has the `aqlthings.premium` permission it can't be kicked.