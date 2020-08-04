Chats uses, like many other Plugins, various storage files in the YAML Format ([YAML Ain't Markup Language](http://yaml.org/), Version 1.1) to store persistent data. This includes:

* [Plugin Configuration](https://github.com/G4meMas0n/Chats/wiki/Configurations#plugin-configuration-file-top)
* [Channel Configurations](https://github.com/G4meMas0n/Chats/wiki/Configurations#channel-configuration-files-top)
* [Chatter Configurations](https://github.com/G4meMas0n/Chats/wiki/Configurations#chatter-configuration-files-top)

It's important that you do not break the formatting while you are editing these storage files.<br/>

_For a simple Yaml Introduction, see [this](https://github.com/Animosity/CraftIRC/wiki/Complete-idiot%27s-introduction-to-yaml)._

## Plugin Configuration File [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Configurations)

The configuration options of Chats are stored in the _**config.yml**_ file and looks like:
```YAML
##################################################
# Chats - Plugin Configuration File              #
#                                                #
# Version: 1.0.0                                 #
##################################################

# Sets the auto-save options of persistent channels and chatters:
auto-save:
  # Sets whether auto-save is enabled: (Type: Boolean, Default: true)
  # Note: When disabled, persistent channels and chatters will not automatically saved after an update.
  enabled: true

  # Sets the delay in seconds after the persistent channel or chatter is saved after an update: (Type: Long, Default: 60)
  # Note: Will be ignored when the auto-save option is disabled. (When enabled = false)
  delay: 60

# Sets the default channel: (Type: String, Default: "Global")
# Note: Must be equal to the full-name of an existing persistent channel.
default-channel: "Global"

# Sets the default formats:
format:
  # Sets the default announce format: (Type: String, Default: "{color}{message}")
  # Note: Must include the {message} placeholder.
  announce: "{color}{message}"

  # Sets the default broadcast format: (Type: String, Default: "{color}[{nick}][§aBroadcast§r{color}] {message}")
  # Note: Must include the {message} placeholder.
  broadcast: "{color}[{nick}][§aBroadcast§r{color}] {message}"

  # Sets the default chat format: (Type: String, Default: "{color}[{nick}]§r{sender}{color}: {message}")
  # Note: Must include the {sender} or {sender-plain} placeholder and the {message} placeholder.
  chat: "{color}[{nick}]§r{sender}{color}: {message}"

  # Sets the conversation format: (Type: String, Default: "{color}{con-address} §r{con-partner}{color}: {message}")
  # Note: Must include the {con-address} and the {con-partner} placeholder.
  conversation: "{color}{con-address} {con-partner}{color}: {message}"

# Sets the inform options for joining chatters:
inform:
  # Sets whether a joining chatter will be informed about the currently focused channel: (Type: Boolean, Default: true)
  # Note: When disabled no currently focused channel information will be sent.
  enabled: true

  # Sets the delay in ticks after the joining will be informed about the currently focused channel: (Type: Long, Default: 0)
  # Note: Will be ignored when the inform option is disabled. (When enabled = false)
  delay: 0

# Sets the locale of the plugin: (Type: String, Default: "en")
# Note: Locale names are of the form: "<language>[_<country>[_<variant>]]"
locale: "en"

# Sets the various logging options:
log:
  # Sets the various logging options for the chat:
  chat:
    # Sets whether the chat should be logged colored in the console: (Type: Boolean, Default: true)
    # Note: Will be ignored when the to-console option is disabled. (When to-console = false)
    colored: true

    # Sets whether the chat should be logged to the console: (Type: Boolean, Default: true)
    to-console: true

    # Sets whether the chat should be logged to a log file: (Type: Boolean, Default: true)
    to-file: true

  # Sets whether the plugin should log debug information's to the console: (Type: Boolean, Default: false)
  debug: false
```
<br/>

## Channel Configuration Files [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Configurations)

All persistent channels are stored in the _**channels**_ folder. Each channel storage file name consists of the channel's _**full-name**_ concatenate with the YAML extension (_**.yml**_) and looks like:

```YAML
##################################################
# Chats - Example Channel Configuration File:    #
#                                                #
# Version: 1.0.0                                 #
##################################################

# Sets the full-name of the channel: (Type: String)
# Note: Must be equal to the file name without extension. (Correct file name: Global.yml)
full-name: "Global"

# Sets the short-name of the channel: (Type: String, Default: "")
# Note: An empty string removes the short-name.
short-name: "G"

# Sets the chat-color that the channel will have: (Type: String, Default: "WHITE")
# Note: Must be the name of an existing chat color.
color: "GRAY"

# Sets the password of the channel that will be required to join the channel: (Type: String, Default: "")
# Note: An empty string removes the password.
password: ""

# Sets the maximal distance that the channels chat will have: (Type: Integer, Default: -1)
# Note: A value <= 0 removes the distance.
distance: -1

# Sets whether the channel chat is cross over multiple worlds: (Type: Boolean, Default: true)
# Note: Will be ignored when the channel has a distance. (When distance > 0)
cross-world: true

# Sets whether the channel will announce channel joins and leaves: (Type: Boolean, Default: true)
# Note: When disabled no join and leave announces will be sent event when the join and/or leave is not silent.
verbose: true

# Sets the various formats options of the channel:
format:
  # Sets whether the channel uses its custom formats: (Type: Boolean, Default: false)
  # Note: When disabled or when no custom format exist, the default formats specified in the config.yml will be used.
  use-custom: false

  # Sets the announce format of the channel: (Type: String, Default: "")
  # Note: An empty string removes the custom announce format.
  # Note: Will be ignored when the use-custom option is disabled. (When use-custom = false)
  announce: ""

  # Sets the broadcast format of the channel: (Type: String, Default: "")
  # Note: An empty string removes the custom broadcast format.
  # Note: Will be ignored when the use-custom option is disabled. (When use-custom = false)
  broadcast: "{color}[Broadcast] {message}"

  # Sets the chat format of the channel: (Type: String, Default: "")
  # Note: An empty string removes the custom chat format.
  # Note: Will be ignored when the use-custom option is disabled. (When use-custom = false)
  chat: "{sender}{color}: {message}"

# Sets the chatters that are banned from the channel: (Type: String Array, Default: [])
# Note: Each entry must be equal to the unique-id of an existing chatter.
bans: []

# Sets the chatters that are muted in this channel: (Type: String Array, Default: [])
# Note: Each entry must be equal to the unique-id of an existing chatter.
mutes:
- "5bf0e102-29b2-4345-acf4-644a06e62f09"
```
<br/>

## Chatter Configuration Files [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Configurations)

All chatters are stored in the _**chatters**_ folder. Each chatter storage file name consists of the chatter's _**unique-id**_ concatenate with the YAML extension (_**.yml**_) and looks like:

```YAML
##################################################
# Chats - Example Chatter Configuration File:    #
#                                                #
# Version: 1.0.0                                 #
##################################################

# Sets the uniqueId of the chatter: (Type: String)
# Note: Must be equal to the file name without extension. (Correct file name: 5bf0e102-29b2-4345-acf4-644a06e62f09.yml)
uuid: "5bf0e102-29b2-4345-acf4-644a06e62f09"

# Sets various last options of the chatter:
last:
  # Sets the last known user name the chatter has had: (Type: String)
  name: "TheGameMason"

  # Sets the last time, from the epoch January 1, 1970 UTC, the player has played in milliseconds: (Type: Long)
  played: 1577833200000

# Sets the focused channel of the chatter: (Type: String, Default: "")
# Note: Must be equal to the full-name of an existing persistent channel.
focus: "Global"

# Sets the channel the chatter has joined: (Type: String Array, Default: [])
# Note: Each entry must equal to the full-name of an existing persistent channel.
channels:
- "Global"

# Sets whether the chatter is muted: (Type: Boolean, Default: false)
muted: false

# Sets whether the chatter is social spying: (Type: Boolean, Default: false)
social-spy: false

# Sets the chatters that the chatter is ignoring: (Type: String Array, Default: [])
# Note: Each entry must equal to the unique-id of an existing chatter.
ignores:
- "069a79f4-44e9-4726-a5be-fca90e38aaf5"
```