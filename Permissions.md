Permission Shortcuts:
* [Create Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#create-permissions-top)
* [Delete Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#delete-permissions-top)
* [Focus Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#focus-permissions-top)
* [Force Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#force-permissions-top)
* [Ignore Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#ignore-permissions-top)
* [Join Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#join-permissions-top)
* [Leave Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#leave-permissions-top)
* [List Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#list-permissions-top)
* [Moderate Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#moderate-permissions-top)
* [Modify Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#modify-permissions-top)
* [Message (msg) Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#message-msg-permissions-top)
* [Reload Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#reload-permissions-top)
* [Save Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#save-permissions-top)
* [Social-Spy Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#social-spy-permissions-top)
* [Speak Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#speak-permissions-top)
* [View Permissions](https://github.com/G4meMas0n/Chats/wiki/Permissions#view-permissions-top)
<br/>

## Create Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.create
```
* **Description:** Allows to access the `/channel create` command.
* **Childrens:** `chats.channel`

***

> _Currently not implemented:_
> ```
> chats.create.unlimited
> ```
> * **Description:** Allows to create a unlimited count of new channels.

***

> Might be removed in the future:

```
chats.create.limit
```
* **Description:** Limits the channel creation, that max one channel can be created.

***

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

## Delete Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.delete
```
* **Description:** Allows to access the `/channel delete` command.
* **Childrens:** `chats.channel`

***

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
chats.delete.own
```
* **Description:** Allows to delete owning channels.
<br/>

## Focus Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.focus
```
* **Description:** Allows to access the `/focus` command.

***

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
<br/>

## Force Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

> _Currently not implemented:_
> ```
> chats.force.exempt
> ```
> * **Description:** Allows to being exempt from forcings.
> * **Note:** Players with this permission are not affected from the other force permissions.

***

```
chats.force.focus.<channel>
```
* **Description:** Forces to focus the specified persistent channel on login.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.

***

```
chats.force.join.<channel>
```
* **Description:** Forces to join the specified persistent channel on login.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.

***

```
chats.force.leave.<channel>
```
* **Description:** Forces to leave the specified persistent channel on login and logout.
* **Replacements:**
  * `<channel>`: Should be replaced with the full-name of a persistent channel.
<br/>

## Ignore Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.ignore
```
* **Description:** Allows to access the `/ignore` and `/unignore` command.

***

```
chats.ignore.bypass
```
* **Description:** Allows to bypass ignores.
* **Note:** Players with this permission can message other players even when the other player is ignoring the player.

***

```
chats.ignore.exempt
```
* **Description:** Allows to being exempt from ignores.
* **Note:** Players with this permission can not be ignored.
<br/>

## Join Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.join
```
* **Description:** Allows to access the `/join` command.

***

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

## Leave Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.leave
```
* **Description:** Allows to access the `/leave` command.

***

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

## List Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.list
```
* **Description:** Allows to access the `/channel list` command. 
* **Childrens:** `chats.channel`

***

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
* **Description:** Allows to list **all** channels of all types.
* **Childrens:** `chats.list.type.conversation`, `chats.list.type.persist`, `chats.list.type.standard`
<br/>

## Moderate Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

### Ban Permissions:

```
chats.ban
```
* **Description:** Allows to access the `/channel ban` command.
* **Childrens:** `chats.channel`

***

> _Currently not implemented:_
> ```
> chats.ban.bypass
> ```
> * **Description:** Allows to bypass channel bans.
> * **Note:** Players with this permission can join channels even when the player is banned from the channel.

***

```
chats.ban.exempt
```
* **Description:** Allows to being exempt from channel bans.
* **Note:** Players with this permission can not be banned from channels.
<br/>

### Broadcast Permissions:

```
chats.broadcast
```
* **Description:** Allows to access the `/channel broadcast` command.
* **Childrens:** `chats.channel`
<br/>

### Kick Permissions:

```
chats.kick
```
* **Description:** Allows to access the `/channel kick` command.
* **Childrens:** `chats.channel`

***

```
chats.kick.exempt
```
* **Description:** Allows to being exempt from channel kicks.
* **Note:** Players with this permission can not be kicked from channels.
<br/>

### Mute Permissions:

```
chats.mute
```
* **Description:** Allows to access the `/channel mute` command.
* **Childrens:** `chats.channel`

***

> _Currently not implemented:_
> ```
> chats.mute.bypass
> ```
> * **Description:** Allows to bypass channel mutes.
> * **Note:** Players with this permission can speak in channels even when the player is muted in the channel.

***

```
chats.mute.exempt
```
* **Description:** Allows to being exempt from channel mutes.
* **Note:** Players with this permission can not be muted in channels.
<br/>

### Pardon Permissions:

```
chats.pardon
```
* **Description:** Allows to access the `/channel pardon` command.
* **Childrens:** `chats.channel`
<br/>

### Unmute Permissions:

> _Might be moved to `chats.mute` in the future:_

```
chats.unmute
```
* **Description:** Allows to access the `/channel unmute` command.
* **Childrens:** `chats.channel`
<br/>

### Moderating Permissions:

```
chats.moderate
```
* **Description:** Allows to access moderating commands.
* **Childrens:** `chats.ban`, `chats.broadcast`, `chats.kick`, `chats.mute`, `chats.pardon`, `chats.unmute`

***

```
chats.moderate.own
```
* **Description:** Allows to moderate owning channels.
<br/>

***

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

***

```
chats.moderate.standard.all
```
* **Description:** Allows to moderate **all** standard channels.
<br/>

## Modify Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.modify
```
* **Description:** Allows to access the `/channel modify` command.
* **Childrens:** `chats.channel`

***

```
chats.modify.own
```
* **Description:** Allows to modify owning channels.
* **Note:** Players with this permission can modify all types, except the `owner` type, for owning channels.

***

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
chats.modify.type.*
```
* **Description:** Allows to modify the **all** types.
* **Childrens:** `chats.modify.type.announce-format`, `chats.modify.type.broadcast-format`, `chats.modify.type.chat-format`, `chats.modify.type.color`, `chats.modify.type.cross-world`, `chats.modify.type.custom-format`, `chats.modify.type.distance`, `chats.modify.type.owner`, `chats.modify.type.password`, `chats.modify.type.short-name`

***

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

***

```
chats.modify.standard.all
```
* **Description:** Allows to modify **all** standard channels.
<br/>

## Message (msg) Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.msg
```
* **Description:** Allows to access the `/msg` and `/reply` command.

***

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
<br/>

## Reload Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

'''
chats.reload
'''
* **Description:** Allows to access the `/chats reload` command.
* **Childrens:** `chats.use`

***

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
<br/>

## Save Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

'''
chats.save
'''
* **Description:** Allows to access the `/chats save` command.
* **Childrens:** `chats.use`

***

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
<br/>

## Social-Spy Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.social-spy
```
* **Description:** Allows to access the `/chats social-spy` command.
* **Childrens:** `chats.use`

***

```
chats.social-spy.exempt
```
* **Description:** Allows to being exempt from social-spies.
* **Note:** Players with this permission gets not social-spied.
<br/>

## Speak Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

```
chats.speak
```
* **Description:** Allows speak in channels and to access the `/chat` command.

***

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
<br/>

## View Permissions [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Permissions)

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

> _Might be renamed to 'chats.view.type.formats' in the future:_

```
chats.view.type.format
```
* **Descripion:** Allows to view the `formats` of a channel.
<br/>

```
chats.view.type.moderators
```
* **Descripion:** Allows to view the `moderators` of a channel.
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
chats.view.type.*
```
* **Descripion:** Allows to view all info types of a channel.
* **Childrens:** `chats.view.type.color`, `chats.view.type.cross-world`, `chats.view.type.distance`, `chats.view.type.format`, `chats.view.type.moderators`, `chats.view.type.mutes`, `chats.view.type.owner`, `chats.view.type.password`, `chats.view.type.short-name`, `chats.view.type.type`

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