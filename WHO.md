command | `/who <parameter> (<o>)`
--------|--------------------
function| m_who (s_user.c)
token   | \

### description - //vervollständigen
* Searches for users matching a specified `<parameter>`. Parameter can be a host, a wildcard (*) or a channel.
If a channelname is given, it shows all users on the channel. 
* Search for help? `/who 0 o` shows all opers -> send a notice to all opers `HelpOp -- from <nick>: [Did a /who 0 o]`. Oper with u[mode](MODE#usermodes) +H set are not shown on this list.
