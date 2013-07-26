command | `/kick <#channel>(,<#channel2>,...) <nick>(,<nick2>,...) <reason>`
--------|--------------------------
function| m_kick (channel.c)
token   | H

### description
* Kicks an user from a channel.
* Only channel half operators, operators, admin, founder, oper, server and ulined services can use this command.
* You can kick more than one user from more than one channel at the same time. -> e.g. /kick #channel1,#channel2 user1,user2 -> kicks user1 and 2 from #channel1 and 2
* You must be at least channel halfop, oper or an ulined service to kick users from channel.
* When no `<parameter>` is given your nick will be taken instead.
* You cannot kick someone 
 * while your connection is restricted (u[mode](MODE#usermodes) +R)
 * on a +Y (ch[mode](MODE#channelmodes) channel unless you are a netadmin or ulined service. -> `*** You cannot kick people on <#channel>`
 * who has joined a channel invisible (/[join](JOIN) -i)
 * who has u[mode](MODE#usermodes) +q (kick protected) set
* If an oper kicks an user from a channel while he has not at least channel halfoperator privileges on the channel, a message will send to &OPERMODES: `OperKick [<nick> @ <#channel> -> <targetnick> (<reason>)]`
* Sends you a notice `:*** Invisible: %s tried to kick you from channel %s (%s)` if you are invisible (/[join](JOIN) -i) on the channel and someone tries to kick you.
* Sends you a notice `:*** Cannot kick <nick> from channel <#channel> (usermode +q)`, if you try to kick a protected user ([umode](MODE#usermodes) +q) and you are not a netadmin.

### numeric replies
* returns 403, if the channel name is invalid: `<#channel> :No such channel` 
* returns 482, if you do not have the right channel operator privileges: `<nick> :You're not channel operator`
* returns 441, if you try to kick a user, who is not on the channel: `:They aren't on that channel`