```
(sdeop [<channel>] [<nick>...]) -- Deops <nick> (or the bot if no <nick> is given) in <channel> using services. <channel> is only necessary if the command isn't sent in the channel itself.
(unban [<channel>] [<nick|hostmask>...]) -- Unbans <nick> (or yourself if no <nick> is specified) in <channel>. <channel> is only necessary if the command isn't sent in the channel itself.
(kban [<channel>] <nick|hostmask> [<nick|hostmask>...] [:][<reason>]) -- Bans <nick> in <channel> and kicks anyone affected using <reason> as the kick message if specified. <channel> is only necessary if the command isn't sent in the channel itself. It is recommended to use ':' as a seperator between <nick> and <reason>, otherwise, if there's a nick in the channel matching the first word in reason it will be kicked.
(bm [<nick>]) -- Returns generated banmask for <nick> (or your own if <nick> is not given).
(quit [<message>]) -- Makes the bot quit with <message> if given.
(seen <nick>) -- Returns the last action by <nick> that the bot has seen and how long ago.
(kick [<channel>] <nick> [<nick>...] [:][<reason>]) -- Kicks <nick> in <channel>. <channel> is only necessary if the command isn't sent in the channel itself. It is recommended to use ':' as a seperator between <nick> and <reason>, otherwise, if there's a nick in the channel matching the first word in reason it will be kicked.
(deop [<channel>] [<nick>...]) -- Deops <nick> (or yourself if no <nick> is specified) in <channel>. <channel> is only necessary if the command isn't set in the channel itself.
(raw <command>) -- Sends <command> to the IRC server.
(op [<channel>] [<nick>...]) -- Ops <nick> (or yourself if no <nick> is specified) in <channel>. <channel> is only necessary if the command isn't sent in the channel itself.
(moo takes no arguments) -- Replies with 'pmooooooooooooooooooooooooooooong!'
(hm [<nick>]) -- Returns hostmask for <nick> (or your own if <nick> is not given) if it is known by the bot.
(squiet [<channel>] <nick|hostmask> [<nick|hostmask>...]) -- Quiets <nick> in <channel> using services. <channel> is only necessary if the command isn't sent in the channel itself.
(action <text>) -- Equivalent of /me <text>
(sdevoice [<channel>] [<nick>...]) -- Devoices <nick> (or the bot if no <nick> is given) in <channel> using services. <channel> is only necessary if the command isn't sent in the channel itself.
(svoice [<channel>] [<nick>...]) -- Voices <nick> (or the bot if no <nick> is given) in <channel> using services. <channel> is only necessary if the command isn't sent in the channel itself.
(ban [<channel>] <nick|hostmask> [<nick|hostmask>...]) -- Bans <nick> in <channel>. <channel> is only necessary if the command isn't sent in the channel itself.
(help [<command>]) -- Returns help for <command>. Use the 'list' command to get a list of all available plugins and commands.
(voice [<channel>] [<nick>...]) -- Voices <nick> (or yourself if no <nick> is specified) in <channel>. <channel> is only necessary if the command isn't sent in the channel itself.
(list [<plugin>]) -- Lists plugins if no <plugin> is given, otherwise it lists commands in <plugin>
(unquiet [<channel>] [<nick|hostmask>...]) -- Unquiets <nick> (or yourself if no <nick> is specified) in <channel>. <channel> is only necessary if the command isn't sent in the channel itself.
(echo <text>) -- Replies with the arguments given.
(version takes no arguments) -- Returns the current version of the bot.
(sop [<channel>] [<nick>...]) -- Ops <nick> (or the bot if no <nick> is given) in <channel> using services. <channel> is only necessary if the command isn't sent in the channel itself.
(random takes no arguments) -- Returns random statement
(sunquiet [<channel>] [<nick|hostmask>...]) -- Unquiets <nick> (or yourself if no <nick> is given) in <channel> using services. <channel> is only necessary if the command isn't sent in the channel itself.
(nick <nick>) -- Changes the bot's nick to <nick>.
(join <channel> [<key>,<channel>...]) -- Makes the bot join <channel> using <key> if given.
(ping takes no arguments) -- Checks if the bot is alive.
(quiet [<channel>] <nick|hostmask> [<nick|hostmask>...]) -- Quiets <nick> in <channel>. <channel> is only necessary if the command isn't sent in the channel itself.
(>> <code>) -- Executes <code> in a Python interpreter.
(part [<channel>] [<message>]) -- Parts <channel> with <message> if given. <channel> is only necessary if the command isn't given in the channel itself.
(> <command>) -- Executes <command> on the shell.
(devoice [<channel>] [<nick>...]) -- Devoices <nick> (or yourself if no <nick> is specified) in <channel>. <channel> is only necessary if the command isn't sent in the channel itself.
```