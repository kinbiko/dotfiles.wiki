# General IRC

The following notes are based off of what I've learned when learning about IRC, initially by reading the material on [irchelp](http://www.irchelp.org).

## What is it?

IRC stands for Internet Relay Chat, and allows you to communicate in real time with people all over the world. This works through (separate) networks, or 'nets', of IRC servers. The largest nets are:

- Freenode
- EFnet (the original network. 32k users)
- Undernet
- IRCnet
- DALnet
- NewNet

You connect to these servers using an IRC client. In my case, based on what I've read around the web, this client is going to be weechat.

Channels on these networks usually begin with a `#` symbol. You may also find channels that begin with a `&`, these channels only exist on the server you're currently on.

Nicks are generally not owned by anyone, although smaller nets allow this(?)

Channels are run by operators(marked with `@`), who can control the channel by choosing who may join, must leave, and even who may speak. These are not the same as the IRC server ops, which are marked with a `*`.

## Talking & commands

Commands and text are entered in the same way, except commands begin with a `/`. Spacing and capitalisation matters.

### Some basic commands

| what you type | what happens |
|---------------|--------------|
| `/join #coolness` | you join the channel `#coolness` |
| `/who #coolness` | gives some info on users in the`#coolness` channel |
| `/me is a cool dude` | everyone in the channel sees * yournick is a cool dude *|
| `/leave` | You leave the channel |
| `/whois tomm` | get some info on `tomm` |
| `/nick mynewnick` | changes your nick to `mynewnick` |
| `/msg tomm hi there` | only `tomm` sees the message 'hi there'|
| `/ping #coolness` | gives info on the delay between you and `#coolness`. Also works for users |
| `/dcc tomm` | send a request to chat with tomm over a direct connection. Do not need to be in the same channel for this. |
| `/msg =tomm hello` | after a dcc connection is established, use this format to exchange messages. |
| `/help` | after a dcc connection is established, use this format to exchange messages. |
| `/quit` | quit the client application |
| `/motd` | see the channel's message of the day |

If you are not in a named channel, only commands beginning with `/` will work.

Suggested channels for beginners to join:

```
#new2irc
#newuser
#newbies
#chat
#irchelp
```

# Weechat

Use `weechat-curses` for a prettier interface.
Scroll through channels with `alt+up/down`

[Decent videos on how to use weechat](https://www.youtube.com/playlist?list=PLqv94xWU9zZ1W9lKdZeLnWRQu7r2-_SZJ).


## Connecting to twitch chat

Twitch chat is available as an irc server. [This guide is useful for setting things up](https://gist.github.com/noromanba/df3d975613713f60e6ae). 