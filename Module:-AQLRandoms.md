Roll the dices !

## Configuration ##
There is no configuration required for this module.

If [AQLCharacters](https://github.com/aquilon-fr/AquilonThings/wiki/Module:-AQLCharacters) is loaded on the server the skills feature will be enabled.
This feature allows a player to roll the dices using a character skill and it's associated bonuses.

## Usage ##
This commands is pretty straight forward.

You can use `/random <max>` to get a random result between 1 and `<max>`, if you don't specify a max value the default (20) will be used.

You can add modifiers to the result like so: `/random 100 -9 +2 +1`. This way you will get the result of the dice roll and the final result including modifiers.

If the skills feature is enabled you can also roll with a skill short name like `/random INT -1`. This will roll a default size dice (20) with the INT skill modifiers for the selected character and an additional malus of 1.

## Permissions ##
`aqlthings.random.secret`: Allows player to see secret rolls of other users