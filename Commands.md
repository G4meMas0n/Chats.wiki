Command Shortcuts:
* [General Commands](https://github.com/G4meMas0n/Chats/wiki/Commands#general-commands-top)
* [Channel Commands](https://github.com/G4meMas0n/Chats/wiki/Commands#channel-commands-top)
* [Player Commands](https://github.com/G4meMas0n/Chats/wiki/Commands#player-chatter-commands-top)
<br>

_**Note:** Arguments enclosed in `[ ]` are optional, those enclosed in `< >` are required._

## General Commands [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Commands)

```
/chats
```
* **Description:** The main plugin command.<br/>
* **Permission:** `chats.use`<br/>
* **Usage:** `/chats (help|version|reload|save|cleanup|social-spy)`<br/>

***

```
/chats help
```
* **Description:** Shows a list of available commands or the help of a command.<br/>
* **Permissions:** `chats.use`, `chats.help`<br/>
* **Usage:** `/chats help [<command>]`<br/>

***

```
/chats version
```
* **Description:** Shows the version of this plugin.<br/>
* **Permissions:** `chats.use`, `chats.version`<br/>
* **Usage:** `/chats version`<br/>

***

```
/chats reload
```
* **Description:** Reloads this plugin.<br/>
* **Permissions:** `chats.use`, `chats.reload`<br/>
* **Usage:** `/chats reload [(all|channel|chatter|config)]`<br/>
<br/>

```
/chats reload all
```
* **Description:** Reloads the complete plugin.<br/>
* **Permissions:** `chats.use`, `chats.reload`, `chats.reload.type.all`<br/>
* **Usage:** `/chats reload all`<br/>
<br/>

```
/chats reload channel
```
* **Description:** Reloads all channels or a specific channel.<br/>
* **Permissions:** `chats.use`, `chats.reload`, `chats.reload.type.channel`<br/>
* **Usage:** `/chats reload channel [<channel>]`<br/>
<br/>

```
/chats reload chatter
```
* **Description:** Reloads all chatters or a specific chatter.<br/>
* **Permissions:** `chats.use`, `chats.reload`, `chats.reload.type.chatter`<br/>
* **Usage:** `/chats reload chatter [<player>]`<br/>
<br/>

```
/chats reload config
```
* **Description:** Reloads the plugin configuration.<br/>
* **Permissions:** `chats.use`, `chats.reload`, `chats.reload.type.config`<br/>
* **Usage:** `/chats reload config`<br/>

***

```
/chats save
```
* **Description:** Saves this plugin.<br/>
* **Permissions:** `chats.use`, `chats.save`<br/>
* **Usage:** `/chats save [(all|channel|chatter|config)]`<br/>
<br/>

```
/chats save all
```
* **Description:** Saves the complete plugin.<br/>
* **Permissions:** `chats.use`, `chats.save`, `chats.save.type.all`<br/>
* **Usage:** `/chats save all`<br/>
<br/>

```
/chats save channel
```
* **Description:** Saves all channels or a specific channel.<br/>
* **Permissions:** `chats.use`, `chats.save`, `chats.save.type.channel`<br/>
* **Usage:** `/chats save channel [<channel>]`<br/>
<br/>

```
/chats save chatter
```
* **Description:** Saves all chatters or a specific chatter.<br/>
* **Permissions:** `chats.use`, `chats.save`, `chats.save.type.chatter`<br/>
* **Usage:** `/chats save chatter [<player>]`<br/>
<br/>

```
/chats save config
```
* **Description:** Saves the plugin configuration.<br/>
* **Permissions:** `chats.use`, `chats.save`, `chats.save.type.config`<br/>
* **Usage:** `/chats save config`<br/>

***

```
/chats cleanup
```
* **Description:** Cleans up old chatter storage files.<br/>
* **Permissions:** `chats.use`, `chats.cleanup`<br/>
* **Usage:** `/chats cleanup <days>`<br/>

***

```
/chats social-spy
```
* **Description:** Enables or disables social spying.<br/>
* **Permissions:** `chats.use`, `chats.social-spy`<br/>
* **Usage:** `/chats social-spy [<player> (on|off)]`<br/>

## Channel Commands [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Commands)

```
/channel
```
* **Aliases:** `ch`<br/>
* **Description:** Manages the channels.<br/>
* **Permissions:** `chats.channel`<br/>
* **Usage:** `/channel (ban|broadcast|create|delete|info|kick|list|moderator|modify|mute|pardon|unmute|who)`<br/>

***

```
/channel ban
```
* **Description:** Bans a member from a channel.<br/>
* **Permissions:** `chats.channel`, `chats.ban`<br/>
* **Usage:** `/channel ban <player> <channel>`<br/>

***

```
/channel broadcast
```
* **Aliases:** `bc`<br/>
* **Description:** Broadcasts a message to a channel.<br/>
* **Permissions:** `chats.channel`, `chats.broadcast`<br/>
* **Usage:** `/channel broadcast <channel> <message>`<br/>

***

```
/channel create
```
* **Description:** Creates a new standard channel or a new channel of the specified type.<br/>
* **Permissions:** `chats.channel`, `chats.create`<br/>
* **Usage:** `/channel create <full-name> [<type>]`<br/>
* **Types:** `persist`, `standard`

***

```
/channel delete
```
* **Description:** Deletes a channel.<br/>
* **Permissions:** `chats.channel`, `chats.delete`<br/>
* **Usage:** `/channel delete <channel>`<br/>

***

```
/channel info
```
* **Description:** Shows information's of a channel.<br/>
* **Permissions:** `chats.channel`, `chats.view.info`<br/>
* **Usage:** `/channel info <channel>`<br/>

***

```
/channel kick
```
* **Description:** Kicks a member from a channel.<br/>
* **Permissions:** `chats.channel`, `chats.kick`<br/>
* **Usage:** `/channel kick <player> <channel>`<br/>

***

```
/channel list
```
* **Description:** Lists all available channels.<br/>
* **Permissions:** `chats.channel`, `chats.list`<br/>
* **Usage:** `/channel list [<type>]`<br/>
* **Types:** `conversation`, `persist`, `standard`

***

```
/channel moderator
```
* **Description:** Adds, lists or removes moderators from a channel.<br/>
* **Permissions:** `chats.channel`, `chats.modify`, `chats.modify.type.moderators`<br/>
* **Usage:** `/channel moderator <channel> (add|list|remove)`<br/>
<br/>

```
/channel moderator <channel> add
```
* **Description:** Adds a moderator to a channel.<br/>
* **Permissions:** `chats.channel`, `chats.modify`, `chats.modify.type.moderators`<br/>
* **Usage:** `/channel moderator <channel> add <player>`<br/>
<br/>

```
/channel moderator <channel> list
```
* **Description:** List moderators of a channel.<br/>
* **Permissions:** `chats.channel`, `chats.modify`, `chats.modify.type.moderators`<br/>
* **Usage:** `/channel moderator <channel> list`<br/>
<br/>

```
/channel moderator <channel> remove
```
* **Description:** Removes a moderator from a channel.<br/>
* **Permissions:** `chats.channel`, `chats.modify`, `chats.modify.type.moderators`<br/>
* **Usage:** `/channel moderator <channel> remove <player>`<br/>

***

```
/channel modify
```
* **Description:** Modifies a channel.<br/>
* **Permissions:** `chats.channel`, `chats.modify`<br/>
* **Usage:** `/channel modify <channel> (remove|reset|set)`<br/>
<br/>

```
/channel modify <channel> remove
```
* **Description:** Removes a setting from a channel.<br/>
* **Permissions:** `chats.channel`, `chats.modify`<br/>
* **Usage:** `/channel modify <channel> remove <type>`<br/>
* **Types:** `ànnounce-format`, `broadcast-format`, `chat-format`, `distance`, `owner`, `password`, `short-name`<br/>
<br/>

```
/channel modify <channel> reset
```
* **Description:** Resets a setting from a channel.<br/>
* **Permissions:** `chats.channel`, `chats.modify`<br/>
* **Usage:** `/channel modify <channel> reset <type>`<br/>
* **Types:** `color`, `cross-world`, `custom-format`<br/>
<br/>

```
/channel modify <channel> set
```
* **Description:** Sets a setting of a channel.<br/>
* **Permissions:** `chats.channel`, `chats.modify`<br/>
* **Usage:** `/channel modify <channel> set <type> <value>`<br/>
* **Types:** `announce-format`, `broadcast-format`, `chat-format`, `color`, `cross-world`, `custom-format`, `distance`, `owner`, `password`, `short-name`<br/>

***

```
/channel mute
```
* **Description:** Mutes a member in a channel.<br/>
* **Permissions:** `chats.channel`, `chats.mute`<br/>
* **Usage:** `/channel mute <player> <channel>`<br/>

***

```
/channel pardon
```
* **Alieses:** `unban`<br/>
* **Description:** Pardons a banned player from a channel.<br/>
* **Permissions:** `chats.channel`, `chats.pardon`<br/>
* **Usage:** `/channel pardon <player> <channel>`<br/>

***

```
/channel unmute
```
* **Description:** Unmutes a muted member in a channel.<br/>
* **Permissions:** `chats.channel`, `chats.unmute`<br/>
* **Usage:** `/channel unmute <player> <channel>`<br/>

***

```
/channel who
```
* **Description:** Shows the members of a channel.<br/>
* **Permissions:** `chats.channel`, `chats.view.who`<br/>
* **Usage:** `/channel who <channel>`<br/>

## Player (Chatter) Commands [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Commands)

```
/chat
```
* **Description:** Sends a message in a channel without changing the focused channel.<br/>
* **Permissions:** `chats.speak`<br/>
* **Usage:** `/chat <channel> <message>`<br/>

***

```
/focus
```
* **Description:** Focuses a channel.<br/>
* **Permissions:** `chats.focus`<br/>
* **Usage:** `/focus <channel> [<password>]`<br/>

***

```
/join
```
* **Description:** Joins a new channel.<br/>
* **Permissions:** `chats.join`<br/>
* **Usage:** `/join <channel> [<password>]`<br/>

***

```
/leave
```
* **Description:** Leaves a channel.<br/>
* **Permissions:** `chats.leave`<br/>
* **Usage:** `/leave <channel>`<br/>

***

```
/ignore
```
* **Alieses:** `unignore`<br/>
* **Description:** Ignores or unignores a player.<br/>
* **Permissions:** `chats.ignore`<br/>
* **Usage:** `/ignore [<player>]`, `/unignore [<player>]`<br/>

***

```
/msg
```
* **Alieses:** `pm`, `tell`, `whisper`, `w`<br/>
* **Description:** Starts a conversation with or sends a private message to a player.<br/>
* **Permissions:** `chats.msg`<br/>
* **Usage:** `/msg <player> [<message>]`<br/>

***

```
/reply
```
* **Alieses:** `r`<br/>
* **Description:** Starts a conversation with or sends a private message to your last conversation partner.<br/>
* **Permissions:** `chats.msg`<br/>
* **Usage:** `/reply [<message>]`<br/>