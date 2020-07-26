### Permission Shortcuts:
* [General Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#general-permissions-top)
* [Channel Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#channel-permissions-top)
* [Player Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#player-chatter-permissions-top)
<br/>

## General Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.use
```
* **Description:** Allows to access the main `/chats` command.

***

```
chats.help
```
* **Description:** Allows to access the `/chats help` command.
* **Childrens:** `chats.use`

***

```
chats.version
```
* **Description:** Allows to access the `/chats version` command.
* **Childrens:** `chats.use`

***

```
chats.reload
```
* **Description:** Allows to access the `/chats reload` command.
* **Childrens:** `chats.use`
<br/>

```
chats.reload.type.all
```
* **Description:** Allows to reload the complete plugin.
<br/>

```
chats.reload.type.channel
```
* **Description:** Allows to reload **all** persistent channels.
<br/>

```
chats.reload.type.chatter
```
* **Description:** Allows to reload **all** chatters.
<br/>

```
chats.reload.type.config
```
* **Description:** Allows to reload the plugin configuration.
<br/>

```
chats.reload.type.*
```
* **Description:** Allows to reload all types.
* **Childrens:** `chats.reload.type.all`, `chats.reload.type.channel`, `chats.reload.type.chatter`, `chats.reload.type.config`

***

```
chats.save
```
* **Description:** Allows to access the `/chats save` command.
* **Childrens:** `chats.use`
<br/>

```
chats.save.type.all
```
* **Description:** Allows to save the complete plugin.
<br/>

```
chats.save.type.channel
```
* **Description:** Allows to save **all** persistent channels.
<br/>

```
chats.save.type.chatter
```
* **Description:** Allows to save **all** chatters.
<br/>

```
chats.save.type.config
```
* **Description:** Allows to save the plugin configuration.
<br/>

```
chats.save.type.*
```
* **Description:** Allows to save all types.
* **Childrens:** `chats.save.type.all`, `chats.save.type.channel`, `chats.save.type.chatter`, `chats.save.type.config`

***

```
chats.cleanup
```
* **Description:** Allows to access the `/chats cleanup` command.
* **Childrens:** `chats.use`

***

```
chats.social-spy
```
* **Description:** Allows to access the `/chats social-spy` command.
* **Childrens:** `chats.use`
<br/>

```
chats.social-spy.exempt
```
* **Description:** Allows to being exempt from social-spies.
* **Note:** Players with this permission gets not social-spied.
<br/>

## Channel Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.channel
```
* **Description:** Allows to access the main `/channel` command.

***

```
chats.ban
```
* **Description:** Allows to access the `/channel ban` command.
* **Childrens:** `chats.channel`
<br/>

```
chats.ban.bypass
```
* **Description:** Allows to bypass channel bans.
* **Note:** Players with this permission can join channels even when the player is banned from the channel.
<br/>

```
chats.ban.exempt
```
* **Description:** Allows to being exempt from channel bans.
* **Note:** Players with this permission can not be banned from channels.

***

```
chats.broadcast
```
* **Description:** Allows to access the `/channel broadcast` command.
* **Childrens:** `chats.channel`

***

```
chats.create
```
* **Description:** Allows to access the `/channel create` command.
* **Childrens:** `chats.channel`
<br/>

```
chats.create.unlimited
```
* **Description:** Allows to create a unlimited count of new channels.
<br/>

```
chats.create.type.persist
```
* **Description:** Allows to create new persistent channels.
<br/>

```
chats.create.type.standard
```
* **Description:** Allows to create new standard channels.
<br/>

```
chats.create.type.*
```
* **Description:** Allows to create new channels of all types.
* **Childrens:** `chats.create.type.persist`, `chats.create.type.standard`
<br/>

***

```
chats.delete
```
* **Description:** Allows to access the `/channel delete` command.
* **Childrens:** `chats.channel`
<br/>

```
chats.delete.own
```
* **Description:** Allows to delete owning channels.
<br/>

```
chats.delete.type.persist
```
* **Description:** Allows to delete **all** persistent channels.
<br/>

```
chats.delete.type.standard
```
* **Description:** Allows to delete **all** standard channels.
<br/>

```
chats.delete.type.*
```
* **Description:** Allows to delete **all** channels of all types.
* **Childrens:** `chats.delete.type.persist`, `chats.delete.type.standard`

***

```
chats.kick
```
* **Description:** Allows to access the `/channel kick` command.
* **Childrens:** `chats.channel`
<br/>

```
chats.kick.exempt
```
* **Description:** Allows to being exempt from channel kicks.
* **Note:** Players with this permission can not be kicked from channels.

***

```
chats.list
```
* **Description:** Allows to access the `/channel list` command. 
* **Childrens:** `chats.channel`
<br/>

```
chats.list.type.conversation
```
* **Description:** Allows to list **all** conversation channels.
<br/>

```
chats.list.type.persist
```
* **Description:** Allows to list **all** persistent channels.
<br/>

```
chats.list.type.standard
```
* **Description:** Allows to list **all** standard channels.
<br/>

```
chats.list.type.*
```
* **Description:** Allows to list all channels of all types.
* **Childrens:** `chats.list.type.conversation`, `chats.list.type.persist`, `chats.list.type.standard`

***

```
chats.moderate
```
* **Description:** Allows to access moderating commands.
* **Childrens:** `chats.ban`, `chats.broadcast`, `chats.kick`, `chats.mute`, `chats.pardon`
<br/>

```
chats.moderate.own
```
* **Description:** Allows to moderate owning channels.
<br/>

```
chats.moderate.persist.all
```
* **Description:** Allows to moderate **all** persistent channels.
<br/>

```
chats.moderate.persist.<channel>
```
* **Description:** Allows to moderate the specified persistent channel.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.
<br/>

```
chats.moderate.standard.all
```
* **Description:** Allows to moderate **all** standard channels.

***

```
chats.modify
```
* **Description:** Allows to access the `/channel modify` command.
* **Childrens:** `chats.channel`
<br/>

```
chats.modify.own
```
* **Description:** Allows to modify owning channels.
* **Note:** Players with this permission can modify all types, except the `owner` type, for owning channels.
<br/>

```
chats.modify.persist.all
```
* **Description:** Allows to modify **all** persistent channels.
<br/>

```
chats.modify.persist.<channel>
```
* **Description:** Allows to modify the specified persistent channel.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.
<br/>

```
chats.modify.standard.all
```
* **Description:** Allows to modify **all** standard channels.
<br/>

```
chats.modify.type.announce-format
```
* **Description:** Allows to modify the `announce-format` of a channel.
<br/>

```
chats.modify.type.broadcast-format
```
* **Description:** Allows to modify the `broadcast-format` of a channel.
<br/>

```
chats.modify.type.chat-format
```
* **Description:** Allows to modify the `chat-format` of a channel.
<br/>

```
chats.modify.type.color
```
* **Description:** Allows to modify the `color` of a channel.
<br/>

```
chats.modify.type.cross-world
```
* **Description:** Allows to modify the `cross-world` option of a channel.
<br/>

```
chats.modify.type.custom-format
```
* **Description:** Allows to modify the `custom-format` option of a channel.
<br/>

```
chats.modify.type.distance
```
* **Description:** Allows to modify the `distance` of a channel.
<br/>

```
chats.modify.type.owner
```
* **Description:** Allows to modify the `owner` of a channel.
<br/>

```
chats.modify.type.password
```
* **Description:** Allows to modify the `password` of a channel.
<br/>

```
chats.modify.type.short-name
```
* **Description:** Allows to modify the `short-name` of a channel.
<br/>

```
chats.modify.type.verbose
```
* **Description:** Allows to modify the `verbose` option of a channel.
<br/>

```
chats.modify.type.*
```
* **Description:** Allows to modify the all types.
* **Childrens:** `chats.modify.type.announce-format`, `chats.modify.type.broadcast-format`, `chats.modify.type.chat-format`, `chats.modify.type.color`, `chats.modify.type.cross-world`, `chats.modify.type.custom-format`, `chats.modify.type.distance`, `chats.modify.type.owner`, `chats.modify.type.password`, `chats.modify.type.short-name`, `chats.modify.type.verbose`

***

```
chats.mute
```
* **Description:** Allows to access the `/channel mute` and `/channel unmute` command.
* **Childrens:** `chats.channel`
<br/>

```
chats.mute.bypass
```
* **Description:** Allows to bypass channel mutes.
* **Note:** Players with this permission can speak in channels even when the player is muted in the channel.
<br/>

```
chats.mute.exempt
```
* **Description:** Allows to being exempt from channel mutes.
* **Note:** Players with this permission can not be muted in channels.

***

```
chats.pardon
```
* **Description:** Allows to access the `/channel pardon` command.
* **Childrens:** `chats.channel`

***

```
chats.view.info
```
* **Description:** Allows to access the `/channel info` command.
* **Childrens:** `chats.channel`
<br/>

```
chats.view.info.own
```
* **Description:** Allows to view the Information's of owning channels.
* **Note:** Players with this permission can view all types for owning channels.
<br/>

```
chats.view.info.persist.all
```
* **Description:** Allows to view the Information's of **all** persistent channels.
<br/>

```
chats.view.info.persist.<channel>
```
* **Description:** Allows to view the Information's of the specified persistent channel.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.
<br/>

```
chats.view.info.standard.all
```
* **Description:** Allows to view the Information's of **all** standard channels.

***

```
chats.view.type.color
```
* **Descripion:** Allows to view the `color` of a channel.
<br/>

```
chats.view.type.cross-world
```
* **Descripion:** Allows to view the `cross-world` option of a channel.
<br/>

```
chats.view.type.distance
```
* **Descripion:** Allows to view the `distance` of a channel.
<br/>

```
chats.view.type.formats
```
* **Descripion:** Allows to view the `formats` of a channel.
<br/>

```
chats.view.type.mutes
```
* **Descripion:** Allows to view the `mutes` of a channel.
<br/>

```
chats.view.type.owner
```
* **Descripion:** Allows to view the `owner` of a channel.
<br/>

```
chats.view.type.password
```
* **Descripion:** Allows to view the `password` of a channel.
<br/>

```
chats.view.type.short-name
```
* **Descripion:** Allows to view the `short-name` of a channel.
<br/>

```
chats.view.type.type
```
* **Descripion:** Allows to view the `type` of a channel.
<br/>

```
chats.view.type.verbose
```
* **Description:** Allows to view the `verbose` option of a channel.
<br/>

```
chats.view.type.*
```
* **Descripion:** Allows to view all info types of a channel.
* **Childrens:** `chats.view.type.color`, `chats.view.type.cross-world`, `chats.view.type.distance`, `chats.view.type.formats`, `chats.view.type.mutes`, `chats.view.type.owner`, `chats.view.type.password`, `chats.view.type.short-name`, `chats.view.type.type`, `chats.view.type.verbose`

***

```
chats.view.who
```
* **Description:** Allows to access the `/channel who` command.
* **Childrens:** `chats.channel`
<br/>

```
chats.view.who.own
```
* **Description:** Allows to view the Members of owning channels.
* **Note:** Players with this permission can view all types for owning channels.
<br/>

```
chats.view.who.persist.all
```
* **Description:** Allows to view the Members of **all** persistent channels.
<br/>

```
chats.view.who.persist.<channel>
```
* **Description:** Allows to view the Members of the specified persistent channel.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.
<br/>

```
chats.view.who.standard.all
```
* **Description:** Allows to view the Members of **all** standard channels.
<br/>

## Player (Chatter) Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.focus
```
* **Description:** Allows to access the `/focus` command.
<br/>

```
chats.focus.persist.all
```
* **Description:** Allows to focus **all** persistent channels.
<br/>

```
chats.focus.persist.<channel>
```
* **Description:** Allows to focus the specified persistent channel.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.

***

```
chats.force.exempt
```
* **Description:** Allows to being exempt from forcings.
* **Note:** Players with this permission are not affected from the other force permissions.
<br/>

```
chats.force.focus.<channel>
```
* **Description:** Forces to focus the specified persistent channel on login.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.
<br/>

```
chats.force.join.<channel>
```
* **Description:** Forces to join the specified persistent channel on login.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.
<br/>

```
chats.force.leave.<channel>
```
* **Description:** Forces to leave the specified persistent channel on login and logout.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.

***

```
chats.ignore
```
* **Description:** Allows to access the `/ignore` and `/unignore` command.
<br/>

```
chats.ignore.bypass
```
* **Description:** Allows to bypass ignores.
* **Note:** Players with this permission can message other players even when the other player is ignoring the player.
<br/>

```
chats.ignore.exempt
```
* **Description:** Allows to being exempt from ignores.
* **Note:** Players with this permission can not be ignored.

***

```
chats.join
```
* **Description:** Allows to access the `/join` command.
<br/>

```
chats.join.persist.all
```
* **Description:** Allows to join **all** persistent channels.
<br/>

```
chats.join.persist.<channel>
```
* **Description:** Allows to join the specified persistent channel.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.
<br/>

***

```
chats.leave
```
* **Description:** Allows to access the `/leave` command.
<br/>

```
chats.leave.persist.all
```
* **Description:** Allows to leave **all** persistent channels.
<br/>

```
chats.leave.persist.<channel>
```
* **Description:** Allows to leave the specified persistent channel.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.
<br/>

***

```
chats.msg
```
* **Description:** Allows to access the `/msg` and `/reply` command.
<br/>

```
chat.msg.exempt
```
* **Description:** Allows to being exempt from private messages.
* **Note:** Players with this permission can not be messaged private.
<br/>

```
chats.msg.exempt.bypass
```
* **Description:** Allows to bypass the private message exemption.
* **Note:** Players with this permission can message other players even when the other player is exempted from private messages.

***

```
chats.speak
```
* **Description:** Allows speak in channels and to access the `/chat` command.
<br/>

```
chats.speak.persist.all
```
* **Description:** Allows to speak in **all** persistent channels.
<br/>

```
chats.speak.persist.<channel>
```
* **Description:** Allows to speak in the specified persistent channel.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.