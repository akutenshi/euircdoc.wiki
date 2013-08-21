* Syntax: `/mode <#channel> +b nick!user@host` 
* nick, user and host may be a wildcard. Use * for any number of chars (including 0) and ? for exactly 1 char
* users, who match a banmask, may not send messages to the channel. Anyway they may send messages, if ...
 * they are voiced (chmode +v), halfop (chmode +h), op (chmode +o), admin (chmode +a) or owner (chmode +q)
* they are not able to (re)join the channel, except ...
 * they are additionally invited (match an invite mask) -> chmode +I
 * they forced a join ([join](join) -f)
* they are not able to change their nickname via /[nick](nick) while on this channel
 * Return error: `<#channel> Cannot change nickname while banned on channel`