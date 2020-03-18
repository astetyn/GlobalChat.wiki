# Welcome to the GlobalChat wiki!

Note that these permissions must be active in bungeecord context.

If you don't have time and you just want to give admin-permissions, give _globalchat.admin_ or
_globalchat.helper_ for basic permissions.

**Commands usage:** 

`/msg <receiver> <message>`
* Sends private message to receiver. (_Can be seen with socialspy_)

`/r <message>`
* Sends private message to latest receiver. (_Can be seen with socialspy_)

`/ignore <nickname>`
* Ignores all incoming messages from ignored player.

`/setcolor <index> [nickname]`
* Set color for chat. Without globalchat.setcolor permission player won't have a color.
* _Require permission:_ globalchat.setcolor _or_ globalchat.admin for [nickname]

`/gkick <nickname> [reason]`
* Kick player from proxy.
* _Require permission:_ globalchat.kick

`/mute <nickname>`
* Mute player. Cant send any type of message.
* _Require permission:_ globalchat.mute

`/muteall`
* Mute all players. Cant send any type of message.
* _Require permission:_ globalchat.muteall

`/unmute <nickname>`
* Unmute player.
* _Require permission:_ globalchat.mute

`/socialspy`
* Turn ON/OFF socialspy. Can read private messages.
* _Require permission:_ globalchat.socialspy

`/a`
* Turn ON/OFF admin chat.
* _Require permission:_ globalchat.adminchat (_With this permission your messages wont be checked by message checker_)

`/nick <nickname> [playersName]`
* Change the nickname of player in global messages.
* If nickname is "delete" e.g. /nick delete, then the nickname will be erased.
* _Require permission:_ globalchat.changenick

`/gcreload`
* Reloads the config.
* _Require permission:_ globalchat.admin