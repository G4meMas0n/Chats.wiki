Command Shortcuts:
* [General Commands](https://github.com/G4meMas0n/Chats/wiki/Commands#general-commands-top)
* [Channel Commands](https://github.com/G4meMas0n/Chats/wiki/Commands#channel-commands-top)
* [Player Commands](https://github.com/G4meMas0n/Chats/wiki/Commands#player-chatter-commands-top)
<br/>

_**Note:** Arguments enclosed in `[ ]` are optional, those enclosed in `< >` are required._

## General Commands [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Commands)

```
/chats
```
* **Description:** The main plugin command.
* **Permission:** `chats.use`
* **Usage:** `/chats (help|version|reload|save|cleanup|social-spy)`

***

```
/chats help
```
* **Description:** Shows a list of available commands or the help of a command.
* **Permissions:** `chats.use`, `chats.help`
* **Usage:** `/chats help [<command>]`

***

```
/chats version
```
* **Description:** Shows the version of this plugin.
* **Permissions:** `chats.use`, `chats.version`
* **Usage:** `/chats version`

***

```
/chats reload
```
* **Description:** Reloads this plugin.
* **Permissions:** `chats.use`, `chats.reload`
* **Usage:** `/chats reload [(all|channel|chatter|config)]`
<br/>

```
/chats reload all
```
* **Description:** Reloads the complete plugin.
* **Permissions:** `chats.use`, `chats.reload`, `chats.reload.type.all`
* **Usage:** `/chats reload all`
<br/>

```
/chats reload channel
```
* **Description:** Reloads all channels or a specific channel.
* **Permissions:** `chats.use`, `chats.reload`, `chats.reload.type.channel`
* **Usage:** `/chats reload channel [<channel>]`
<br/>

```
/chats reload chatter
```
* **Description:** Reloads all chatters or a specific chatter.
* **Permissions:** `chats.use`, `chats.reload`, `chats.reload.type.chatter`
* **Usage:** `/chats reload chatter [<player>]`
<br/>

```
/chats reload config
```
* **Description:** Reloads the plugin configuration.
* **Permissions:** `chats.use`, `chats.reload`, `chats.reload.type.config`
* **Usage:** `/chats reload config`

***

```
/chats save
```
* **Description:** Saves this plugin.
* **Permissions:** `chats.use`, `chats.save`
* **Usage:** `/chats save [(all|channel|chatter|config)]`
<br/>

```
/chats save all
```
* **Description:** Saves the complete plugin.
* **Permissions:** `chats.use`, `chats.save`, `chats.save.type.all`
* **Usage:** `/chats save all`
<br/>

```
/chats save channel
```
* **Description:** Saves all channels or a specific channel.
* **Permissions:** `chats.use`, `chats.save`, `chats.save.type.channel`
* **Usage:** `/chats save channel [<channel>]`
<br/>

```
/chats save chatter
```
* **Description:** Saves all chatters or a specific chatter.
* **Permissions:** `chats.use`, `chats.save`, `chats.save.type.chatter`
* **Usage:** `/chats save chatter [<player>]`
<br/>

```
/chats save config
```
* **Description:** Saves the plugin configuration.
* **Permissions:** `chats.use`, `chats.save`, `chats.save.type.config`
* **Usage:** `/chats save config`

***

```
/chats cleanup
```
* **Description:** Cleans up old chatter storage files.
* **Permissions:** `chats.use`, `chats.cleanup`
* **Usage:** `/chats cleanup <days>`

***

```
/chats social-spy
```
* **Description:** Enables or disables social spying.
* **Permissions:** `chats.use`, `chats.social-spy`
* **Usage:** `/chats social-spy [<player> (on|off)]`
<br/>

## Channel Commands [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Commands)

```
/channel
```
* **Aliases:** `ch`
* **Description:** Manages the channels.
* **Permissions:** `chats.channel`
* **Usage:** `/channel (ban|broadcast|create|delete|info|kick|list|moderator|modify|mute|pardon|unmute|who)`

***

```
/channel ban
```
* **Description:** Bans a member from a channel.
* **Permissions:** `chats.channel`, `chats.ban`
* **Usage:** `/channel ban <player> <channel>`

***

```
/channel broadcast
```
* **Aliases:** `bc`<br/>
* **Description:** Broadcasts a message to a channel.
* **Permissions:** `chats.channel`, `chats.broadcast`
* **Usage:** `/channel broadcast <channel> <message>`

***

```
/channel create
```
* **Description:** Creates a new standard channel or a new channel of the specified type.
* **Permissions:** `chats.channel`, `chats.create`
* **Usage:** `/channel create <full-name> [<type>]`
* **Types:** `persist`, `standard`

***

```
/channel delete
```
* **Description:** Deletes a channel.
* **Permissions:** `chats.channel`, `chats.delete`
* **Usage:** `/channel delete <channel>`

***

```
/channel info
```
* **Description:** Shows information's of a channel.
* **Permissions:** `chats.channel`, `chats.view.info`
* **Usage:** `/channel info <channel>`

***

```
/channel kick
```
* **Description:** Kicks a member from a channel.
* **Permissions:** `chats.channel`, `chats.kick`
* **Usage:** `/channel kick <player> <channel>`

***

```
/channel list
```
* **Description:** Lists all available channels.
* **Permissions:** `chats.channel`, `chats.list`
* **Usage:** `/channel list [<type>]`
* **Types:** `conversation`, `persist`, `standard`

***

```
/channel moderator
```
* **Description:** Adds, lists or removes moderators from a channel.
* **Permissions:** `chats.channel`, `chats.modify`, `chats.modify.type.moderators`
* **Usage:** `/channel moderator <channel> (add|list|remove)`
<br/>

```
/channel moderator <channel> add
```
* **Description:** Adds a moderator to a channel.
* **Permissions:** `chats.channel`, `chats.modify`, `chats.modify.type.moderators`
* **Usage:** `/channel moderator <channel> add <player>`
<br/>

```
/channel moderator <channel> list
```
* **Description:** List moderators of a channel.
* **Permissions:** `chats.channel`, `chats.modify`, `chats.modify.type.moderators`
* **Usage:** `/channel moderator <channel> list`
<br/>

```
/channel moderator <channel> remove
```
* **Description:** Removes a moderator from a channel.
* **Permissions:** `chats.channel`, `chats.modify`, `chats.modify.type.moderators`
* **Usage:** `/channel moderator <channel> remove <player>`

***

```
/channel modify
```
* **Description:** Modifies a channel.
* **Permissions:** `chats.channel`, `chats.modify`
* **Usage:** `/channel modify <channel> (remove|reset|set)`
<br/>

```
/channel modify <channel> remove
```
* **Description:** Removes a setting from a channel.
* **Permissions:** `chats.channel`, `chats.modify`
* **Usage:** `/channel modify <channel> remove <type>`
* **Types:** `ànnounce-format`, `broadcast-format`, `chat-format`, `distance`, `owner`, `password`, `short-name`
<br/>

```
/channel modify <channel> reset
```
* **Description:** Resets a setting from a channel.
* **Permissions:** `chats.channel`, `chats.modify`
* **Usage:** `/channel modify <channel> reset <type>`
* **Types:** `color`, `cross-world`, `custom-format`
<br/>

```
/channel modify <channel> set
```
* **Description:** Sets a setting of a channel.
* **Permissions:** `chats.channel`, `chats.modify`
* **Usage:** `/channel modify <channel> set <type> <value>`
* **Types:** `announce-format`, `broadcast-format`, `chat-format`, `color`, `cross-world`, `custom-format`, `distance`, `owner`, `password`, `short-name`

***

```
/channel mute
```
* **Description:** Mutes a member in a channel.
* **Permissions:** `chats.channel`, `chats.mute`
* **Usage:** `/channel mute <player> <channel>`

***

```
/channel pardon
```
* **Alieses:** `unban`
* **Description:** Pardons a banned player from a channel.
* **Permissions:** `chats.channel`, `chats.pardon`
* **Usage:** `/channel pardon <player> <channel>`

***

```
/channel unmute
```
* **Description:** Unmutes a muted member in a channel.
* **Permissions:** `chats.channel`, `chats.unmute`
* **Usage:** `/channel unmute <player> <channel>`

***

```
/channel who
```
* **Description:** Shows the members of a channel.
* **Permissions:** `chats.channel`, `chats.view.who`
* **Usage:** `/channel who <channel>`
<br/>

## Player (Chatter) Commands [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Commands)

```
/chat
```
* **Description:** Sends a message in a channel without changing the focused channel.
* **Permissions:** `chats.speak`
* **Usage:** `/chat <channel> <message>`

***

```
/focus
```
* **Description:** Focuses a channel.
* **Permissions:** `chats.focus`
* **Usage:** `/focus <channel> [<password>]`

***

```
/join
```
* **Description:** Joins a new channel.
* **Permissions:** `chats.join`
* **Usage:** `/join <channel> [<password>]`

***

```
/leave
```
* **Description:** Leaves a channel.
* **Permissions:** `chats.leave`
* **Usage:** `/leave <channel>`

***

```
/ignore
```
* **Alieses:** `unignore`
* **Description:** Ignores or unignores a player.
* **Permissions:** `chats.ignore`
* **Usage:** `/ignore [<player>]`, `/unignore [<player>]`

***

```
/msg
```
* **Alieses:** `pm`, `tell`, `whisper`, `w`
* **Description:** Starts a conversation with or sends a private message to a player.
* **Permissions:** `chats.msg`
* **Usage:** `/msg <player> [<message>]`

***

```
/reply
```
* **Alieses:** `r`
* **Description:** Starts a conversation with or sends a private message to your last conversation partner.
* **Permissions:** `chats.msg`
* **Usage:** `/reply [<message>]`