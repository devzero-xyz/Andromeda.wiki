event is always used when creating commands and handlers inside plugins for Andromeda. This page will explain what this argument includes. To see how its used check out _The types of handlers_ or _Creating Commands_.

***


What events contains:  
An example \/  
```event: "type: pubmsg, source: BWBellairs!~bwbellair@botters/BWBellairs, target: #ezzybot, arguments: ['+>> str(event)'], tags: []"  ```
When viewing the messages in terminal or in your bots log, "type" is shown as "command"

type: The type of message received from the server (EDITOR: list types here)  
source: The host of the nick that sent the message  
target: The channel the message was sent to, if a person has queried the bot it will be their nick instead  
arguments: Andromeda automatically converts the irc message received into a list of arguments making it easy to write commands/handlers  
tags: This is quite difficult to explain so heres the link instead (http://ircv3.net/specs/core/message-tags-3.2.html)

***

Explaining Arguments:
Arguments is different for each message type, the different types of arguments will be explained below.  
* on_pubmsg: The first argument will be the message received ("Everything after :")  
```-- command: pubmsg, source: zz!watching@pisg/dev/zz, target: #ezzybot, arguments: ['<3'], tags: None```