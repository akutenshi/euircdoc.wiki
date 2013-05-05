command | `/kick <#channel>(,<#channel2>,...) <nick>(,<nick2>,...) <reason>`
--------|--------------------------
function| m_kick (channel.c)
token   | H

### description
* You can kick more than one user from more than one channel at the same time. -> e.g. /kick #channel1,#channel2 user1,user2 -> kicks user1 and 2 from #channel1 and 2
* You must be at least channel halfop, oper or an ulined service to kick users from channel.
* When no <commend> is given your nick will be taken as commend
* You cannot kick someone while your connection is restricted (u[mode](MODE#usermodes) +R)
* You cannot kick someone on a +Y (ch[mode](MODE#channelmodes) channel unless you are a netadmin or ulined service. -> `*** You cannot kick people on <#channel>`
* `OperKick [<nick> @ <#channel> -> <targetnick> (<reason>)]`