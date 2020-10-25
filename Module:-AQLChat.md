Need a configurable chat system ? AQLChat is the solution.

## Configuration ##
In order to use the chat system you have to configure channels.

Channels are configured in the main AquilonThings config file (`plugins/AquilonThings/config.yml`) under the `channels` key.

**Example:**
```
channels:
  Local:
    nick: L
    color: 'f'
    distance: 200
    format: '{color}[{nick}] &7&o{sender_rp}{color}: {message}'
```

Each channel is made up of a **name** (ex: `Local`), a **nickname** or shorthand (ex: `L`), a **[minecraft color code](https://minecraft.gamepedia.com/Formatting_codes)** (ex: `f`) and a **format**.

The format describes how the message will be displayed in game. It can contains special patterns that will be replaced when the message is sent.

Here is a small list of those patterns:
* `{color}`: channel color, all text placed after this will be written in this color.
* `{nick}`: channel nickname (or shorthand), it can be usefull to show players which channel the message was sent to.
* `{sender_color}`: the player color (based on it's rank)
* `{sender_prefix}`: the player rank prefix (based on it's rank)
* `{sender_suffix}`: the player rank suffix (based on it's rank)
* `{sender_name}`: the player name (Username)
* `{sender}`: the decorated player name (based on it's rank), this is the same as: `{sender_prefix}{sender_color}{sender_name}{sender_suffix}`
* `{sender_rp}`: the role-play name of the player (also called display name by minecraft)

A channel can also have a **distance**, if this distance is greater than zero the message will only be sent to the players in a radius around the sender. This distance is expressed in blocks.

## Usage ##
_TODO_

## Permissions ##
_TODO_