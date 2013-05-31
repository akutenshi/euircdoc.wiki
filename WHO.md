command | `/who <parameter> (<o>)`
--------|--------------------
function| m_who (s_user.c)
token   | \

### description - //vervollständigen
* Searches for users matching a specified `<parameter>`. Parameter can be a host, a wildcard (*) or a channel.
* If a channelname is given and you are on that channel (or you are a netadmin), it shows all users on the channel. Otherwise you are not a channel member, it shows all not invisible users (u[mode](mode#usermodes) +i) from that channel.
* Does not show users on a ch[mode](mode#channelmodes) +Y channel unless you are a netadmin.
* Search for help? `/who 0 o` shows all opers -> send a notice to all opers `HelpOp -- from <nick>: [Did a /who 0 o]`. Oper with u[mode](MODE#usermodes) +H set are not shown on this list.
* If you do a `/who <#channel> o`, it shows all opers on the channel, who are not hiding their oper modes (u[mode](mode#usermodes) +H) 
