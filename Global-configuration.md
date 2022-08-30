Some settings are managed globally, they are detailed here.

## Database ##
`database.address`: Hostname of the MySQL/MariaDB server  
`database.port`: TCP port to connect to  
`database.user`: Database username for authentication  
`database.password`: Database password for authentication  
`database.base`: Name of the base to use  
`database.secure`: Whether to enable certificate validation or not (default: enabled)  

## Ranks ##
Here you can specify the ranks and their associated display options.

A rank is determined by the player's primary group according to the permission manager (LuckPerms).

All ranks are listed under `players.ranks`. Each entry is made up of a name (the key, name of the group) and 3 options:

- `color`: The name of the color for this rank
- `prefix`: A text to display before the player name (can contain color code with '&')
- `suffix`: Same as prefix but displayed after the player name