## Built in services aliasing for ChanServ, Memoserv, NickServ and OperServ  
* The following commands sends messages directly to the specified services name via [PRIVMSG](privmsg)
* They need at least 1 parameter

command | `/chanserv <parameters>` or `/cs <parameters>`
---------|-----------------------
function | m_chanserv ([s_user.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_serv.c#L2529))
token    | j

command | `/nickserv <parameters>` or `/ns <parameters>`
---------|-----------------------
function | m_nickserv ([s_user.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_user.c#L1673))
token    | i

command | `/operserv <parameters>`
---------|-----------------------
function | m_operserv ([s_user.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_user.c#L1692))
token    | k

command | `/memoserv <parameters>` or `/ms <parameters>`
---------|-----------------------
function | m_memoserv ([s_user.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_user.c#L1654))
token    | l

### numeric replies
* Returns 440, if the services are down: `Services are currently down. Please try again later.`
* Returns 412, if the not parameter is given: `No text to send`


***


command | `/services <parameters>` 
---------|-----------------------
function | m_services ([s_user.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_user.c#L1796))
token    | m

* If the first `<parameter>` starts with # (channel name) then it calls the function m_chanserv, otherwise it calls m_nickserv
* If there is no second parameter, it also calls m_nickserv
* If the first `<parameter>` is "help" the user in instructed to use /cs, /ns or /ms HELP for the help he needs.

