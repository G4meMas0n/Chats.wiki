Chats uses various Placeholder in its Formats to format all chat actions. These are divided into:
* [Channel Placeholders](https://github.com/G4meMas0n/Chats/wiki/Placeholders#channel-placeholders-top)
* [Conversation Placeholders](https://github.com/G4meMas0n/Chats/wiki/Placeholders#conversation-placeholders-top)
* [Sender Placeholders](https://github.com/G4meMas0n/Chats/wiki/Placeholders#sender-placeholders-top)
<br/>

_**Note:** All Placeholders that get not replaced, will be stripped from the final message._

## Channel Placeholders [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Placeholders)
These Placeholders are available for all three channel formats `announce-format`, `broadcast-format`, `chat-format` in the [Plugin Configuration](https://github.com/G4meMas0n/Chats/wiki/Configurations#plugin-configuration-file-top) and the [Channel Configurations](https://github.com/G4meMas0n/Chats/wiki/Configurations#channel-configuration-files-top).

* `{color}`: Will be replaced with the channels color code.
* `{name}`: Will be replaced with the channels full-name.
* `{nick}`: Will be replaced with the channels short-name.

## Conversation Placeholders [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Placeholders)
These Placeholders are only available for the `conversation-format` in the [Plugin Configuration](https://github.com/G4meMas0n/Chats/wiki/Configurations#plugin-configuration-file-top).

* `{con-address}`: Will be replaced with the conversation address. ("To" or "From")
* `{con-partner}`: Will be replaced with the partners/senders display name.

## Sender Placeholders [(TOP)](https://github.com/G4meMas0n/Chats/wiki/Placeholders)
These Placeholders are only available for the `chat-format` in the [Plugin Configuration](https://github.com/G4meMas0n/Chats/wiki/Configurations#plugin-configuration-file-top) and the [Channel Configurations](https://github.com/G4meMas0n/Chats/wiki/Configurations#channel-configuration-files-top).

* `{message}`: Will be replaced with the senders message.
* `{sender}`: Will be replaced with the senders display name.
* `{sender-plain}` Will be replaced with the senders name.
* `{world}`: Will be replaced with the senders world name.

### Placeholders only available with [Vault](https://www.spigotmc.org/resources/vault.34315/):

* `{sender-prefix}`: Will be replaced with the senders prefix.
* `{sender-suffix}`: Will be replaced with the senders suffix.
* `{group}`: Will be replaced with the senders primary group name. 
* `{group-prefix}`: Will be replaced with the senders primary group prefix.
* `{group-suffix}`: Will be replaced with the senders primary group suffix.