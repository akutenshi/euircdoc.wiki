### Overview of known euircd commands
* **unr** = unregistered; **u** = user; **Serv** = server; **D** = developer; **S** = service; **Z** = agent; **N** = netadmin; **a** = services admin; **A** = server administrator; **o** = global irc operator; **O** = local irc operator; **U** = Uline
* **(l)** = local; **(a)** = any server
* **(%)** = channel half op; **(@)** = channel op; **(!)** = channel admin 

command  |   description                           |  unr | u | O | o | A | a | N | Z | S | D | Serv | U  
---------|-----------------------------------------|------|---|---|---|---|---|---|---|---|---|------|---
[ADMIN](ADMIN)    |show servers admin              |      |x  |   |   |   |   |   |   |   |   |      
[ADDLINE](ADDLINE)  |add line to config            |      |   |   |x  |   |x  |   |   |   |   |
[AWAY](AWAY)     | mark user as being away         |      |x  |   |   |   |   |   |   |   |   |
[BOTMOTD](BOTMOTD) |show bot message of the day    |      |x  |   |   |   |   |   |   |   |   |
[CAP](CAP)      | capabilities...                  |      |x  |   |   |   |   |   |   |   |   |
[CHANSERV](SERVICES) | alias for sending messages to chanserv                                        |      |x  |   |   |   |   |   |   |   |   |
[CHGHOST](CHGHOST)  | change users host             |      |   |   |   |x   |   |x   |   |   |   |
[CHGIDENT](CHGIDENT) | change users ident           |      |   |   |   | x  |   |x   |   |   |   |
[CLOSE](CLOSE)    |                                |      |   |   |x(l)   |   |   |   |   |   |   |
[COMMUNITY](COMMUNITY) |                           |      |x   |   |   |   |   |   |   |   |   | 
**command** | **description** | **unr** | **u** | **O** | **o** | **A** | **a** | **N** | **Z** | **S** | **D** | **Serv**| **U**
[CONNECT](CONNECT)  |connect a (remote) server to the network |      |   |x(l)   |x(a)   |   |   |   |   |   |   |
[CS](SERVICES)       | alias for sending messages to chanserv                                        |      |x   |   |   |   |   |   |   |   |   |
[DIE](DIE)      | stop ircd process                |      |   |x(l)|x(l)|   |   |   |   |   |   |
[DNS](DNS)      | dns resolving                    |      |   |   |x   |   |   |   |   |   |   |x
[ERROR](ERROR)   * |                               |      |x   |   |   |   |   |   |   |   |   |
[GLINE](TKL)    |ban a host from the network       |      |  |x   |x   |   |   |   |   |   |   |
[GLOBOPS](GLOBOPS)  | write globops message |      |   |   |   |   |   |   |   |   |   |
[GZLINE](TKL)   |ban an ip from the network        |      |   |x   |x   |   |   |   |   |   |   |
[HASH](HASH)     |                                 |      |   |   |x   |   |   |   |   |   |   |x
[HELPSERV](SERVICES) |                             |      |x   |   |   |   |   |   |   |   |   |
**command** | **description** | **unr** | **u** | **O** | **o** | **A** | **a** | **N** | **Z** | **S** | **D** | **Serv**| **U**
[HTM](HTM)      |                                  |      |   |   |x   |   |   |   |   |   |   |
[IDENTIFY](IDENTIFY) |                             |      |x   |   |   |   |   |   |   |   |   |
[INFO](INFO)     |                                 |      |x   |   |   |   |   |   |   |   |   |
[INVITE](INVITE) *  | invite user to channel       |      |x   |   |   |   |   |   |   |   |   |
[ISON](ISON)     | is online?                      |      |x   |   |   |   |   |   |   |   |   |
[JOIN](JOIN)  *  | join a channel                  |      |x   |   |   |   |   |   |   |   |   |
[KICK](KICK)     | kick user from channel          |      |x(%)   |   |x   |   |   |   |   |   |   |x |x
[KILL](KILL)     | quit user from irc              |      |   |x   |   |   |   |   |   |   |   |
[KLINE](TKL)    |ban a host from the server        |      |   |x   |x   |   |   |   |   |   |   |
[KNOCK](KNOCK)    |                                |      |x   |   |   |   |   |   |   |   |   |
**command** | **description** | **unr** | **u** | **O** | **o** | **A** | **a** | **N** | **Z** | **S** | **D** | **Serv**| **U**
[LAG](LAG)      |                                  |      |x   |   |   |   |   |   |   |   |   |
[LICENSE](LICENSE)  |                              |      |x   |   |   |   |   |   |   |   |   |
[LINKS](LINKS)    |                                |      |x   |   |   |   |   |   |   |   |   | 
[LIST](LIST)     | list channels                   |      |x   |   |   |   |   |   |   |   |   | 
[LOCOPS](LOCOPS)   |                               |      |x   |   |   |   |   |   |   |   |   |
[LUSERS](LUSERS)   |                               |      |x   |   |   |   |   |   |   |   |   | 
[MAN](MAN)      |                                  |      |x   |   |   |   |   |   |   |   |   |
[MAP](MAP)      |                                  |      |x   |   |   |   |   |   |   |   |   |
[MEMOSERV](SERVICES) |alias for sending messages to memoserv|      |x   |   |   |   |   |   |   |   |   |
[MKPASSWD](MKPASSWD) |                             |      |   |x   |   |   |   |   |   |   |   |
**command** | **description** | **unr** | **u** | **O** | **o** | **A** | **a** | **N** | **Z** | **S** | **D** | **Serv**| **U**
[MODE](MODE) *    | set modes                      |      |x  |   |   |   |   |   |   |   |   |
[MOTD](MOTD)     |                                 |      |x  |   |   |   |   |   |   |   |   |
[MS](SERVICES)       | alias for sending messages to memoserv|      |x   |   |   |   |   |   |   |   |   |
[NAMES](NAMES)    | list users on a channel        |      |x  |   |   |   |   |   |   |   |   |
[NETINFO](NETINFO)  |                              |      |   |   |   |   |   |   |   |   |   |
[NICK](NICK) * | set nickname                      |x     |   |   |   |   |   |   |   |   |   |
[NICKSERV](SERVICES) |alias for sending messages to nickserv|      |x   |   |   |   |   |   |   |   |   |
[NJOIN](NJOIN)    |                                |      |   |   |   |   |   |   |   |   |   |x
[NOTICE](NOTICE) *  | send messages                |      |x  |   |   |   |   |   |   |   |   |
[NS](SERVICES) |alias for sending messages to nickserv|      |x   |   |   |   |   |   |   |   |   |
**command** | **description** | **unr** | **u** | **O** | **o** | **A** | **a** | **N** | **Z** | **S** | **D** | **Serv**| **U**
[OPER](OPER)     |                                 |      |x  |   |   |   |   |   |   |   |   |
[OPERMOTD](OPERMOTD) |                             |      |   |x   |x   |   |   |   |   |   |   |
[OPERSERV](SERVICES) |alias for sending messages to operserv|      |   |   |x   |   |   |   |   |   |   |
[PART](PART)   *  | leave a channel                |      |x  |   |   |   |   |   |   |   |   |
[PASS](PASS)     |                                 |      |x  |   |   |   |   |   |   |   |   |
[PING](PING)     | ping user / server              |      |x  |   |   |   |   |   |   |   |   |
[PONG](PONG)     | response to ping                |x     |   |   |   |   |   |   |   |   |   |
[PRIVMSG](PRIVMSG) * | send messages               |      |x  |   |   |   |   |   |   |   |   |
[PROTOCTL](PROTOCTL) | tells the ircd what the client supports |x      |   |   |   |   |   |   |   |   |   |
[QUIT](QUIT)  *   | disconnects you from irc       |      |x  |   |   |   |   |   |   |   |   |
**command** | **description** | **unr** | **u** | **O** | **o** | **A** | **a** | **N** | **Z** | **S** | **D** | **Serv** | **U**
[REHASH](REHASH)   |rehash ircd.conf file          |      |   |x(l)|x(l)|   |   |x(a)|   |   | |  |x(a) 
[RESTART](RESTART)  | restart the ircd             |      |   |x(l)|x(l)|   |   |x(a)|   |   |   | |x(a)
[RULES](RULES)    | show the rules for the server  |      |x  |   |   |   |   |   |   |   |   |
[SAJOIN](SAJOIN)   |force an user to join a channel|      |   |   |   |   |x   |   |   |   |   |
[SAMODE](SAMODE)   | Set channelmodes              |      |   |x   |x   |   |   |   |   |   |   |x
[SDESC](SDESC)    | Set server info                |      |   |   |   |x   |   |x   |   |   |   |
[SETHOST](SETHOST)  |change your host              |      |   |x   |x   |   |   |   |   |   |   |
[SETIDENT](SETIDENT) |change your ident            |      |   |x   |x   |   |   |   |   |   |   |
[SETNAME](SETNAME)  |change real name              |x     |   |   |   |   |   |   |   |   |   |
[SERVER](SERVER)   | used by servers to connect    |x     |   |   |   |   |   |   |   |   |   |
**command** | **description** | **unr** | **u** | **O** | **o** | **A** | **a** | **N** | **Z** | **S** | **D** | **Serv** | **U**
[SERVICES](SERVICES) |alias for sending messages to chanserv/nickserv|      |x   |   |   |   |   |   |   |   |   |
[SESSION](SESSION)  |                               |      |   |   |x  |   |   |   |   |   |   |
[SETCOLOR](SETCOLOR) | set a html color             |      |x  |   |   |   |   |   |   |   |   |
[SGF](SGF)      |                                   |      |   |   |   |   |   |   |   |x  |   |x
[SILENCE](SILENCE)  | silence an user               |      |x   |   |   |   |   |   |   |   |   |
[SMODE](SMODE)    |                                 |      |   |   |   |   |   |   |   |   |   |x
[SQLINE](SQLINE)   |                                |      |   |   |   |   |   |   |   |   |   |x
[SQUIT](SQUIT) *   |disconnect a server from network|      |   |x  |x  |   |   |   |   |   |   |
[STATS](STATS)    | show some statistics            |      |x  |   |   |   |   |   |   |   |   |
[STATSERV](SERVICES) | alias for sending messages to statsserv|      |x  |   |   |   |   |   |   |   |   |
**command** | **description** | **unr** | **u** | **O** | **o** | **A** | **a** | **N** | **Z** | **S** | **D** | **Serv**| **U**
[SUMMON](SUMMON)   |currently disabled function     |      |x   |   |   |   |   |   |   |   |   |
[SVS2MODE](SVS2MODE) | change other user modes and don't show this|      |   |   |   |   |   |   |   |   |   | |x 
[SVSJOIN](SVSJOIN)  | service make an user join a channel |      |   |   |   |   |   |   |   |   |   | | x
[SVSFLINE](SVSFLINE) |                              |      |   |   |   |   |   |   |   |   |   | |x
[SVSKILL](SVSKILL)  |ends targets connection to irc |      |   |   |   |   |   |   |   |   |   | |x
[SVSMODE](SVSMODE)  | change other user oder channel modes and show this |      |   |   |   |   |   |   |   |   |   | | x
[SVSNICK](SVSNICK)  |change other users nick        |      |   |   |   |   |   |   |   |   |   | |x
[SVSPART](SVSPART)  |let an user part a channel     |      |   |   |   |   |   |   |   |   |   | |x
[SVSUNBAN](SVSUNBAN) |remove a channel ban for an user |      |   |   |   |   |   |   |   |   |   | |x
[SWHOIS](SWHOIS)   |set/change swhois               |      |   |   |   |   |   |   |   |   |   |x |x
**command** | **description** | **unr** | **u** | **O** | **o** | **A** | **a** | **N** | **Z** | **S** | **D** | **Serv**| **U**
[TIME](TIME)     |Show servers time                 |      |x   |   |   |   |   |   |   |   |   |
[TKL](TKL)      | Service function for timed *:lines|      |    |(x)   |(x)   |   |   |   |x   |   |x   |x
[TLINE](TLINE)    |shows how many clients a tkl would affect if set |      |   |x   |x   |   |   |   |   |   |   |
[TLSINFO](TLSINFO)  |show ssl status                |      |x   |   |   |   |   |   |   |   |   |
[TOPIC](TOPIC)  *  |  set topic of a channel        |      |x(%)|   |   |   |   |   |   |   |   |
[TRACE](TRACE)    |    ?                            |      |   |   |x   |   |   |   |   |   |   |
[TSCTL](TSCTL)    |   ?                             |      |   |   |   |   |   |   |   |   |   |
[UNSQLINE](UNSQLINE) |                              |      |   |   |   |   |   |   |   |   |   |x
[USER](USER)     | tells the ircd who you are       |x     |   |   |   |   |   |   |   |   |   |
[USERHOST](USERHOST) | returns the userhost         |      |x   |   |   |   |   |   |   |   |   |
**command** | **description** | **unr** | **u** | **O** | **o** | **A** | **a** | **N** | **Z** | **S** | **D** | **Serv**| **U**
[USERS](USERS)    |this function has been disabled |      |x   |   |   |   |   |   |   |   |   |
[VERSION](VERSION)  | show the ircd vesion         |      |x   |   |   |   |   |   |   |   |   |
[WALLOPS](WALLOPS)  | send notice to +w users      |      |    |x   |x   |   |   |   |   |   |   |
[WATCH](WATCH)    | maintains your notify list     |      |x   |   |   |   |   |   |   |   |   |
[WEBIRC](WEBIRC)   | webirc clients tell the ircd that they are webirc |x      |   |   |   |   |   |   |   |   |   |
[WHO](WHO)      | list users                       |      |(x) |x   |x   |   |   |   |   |   |   |
[WHOIS](WHOIS)    | show some information about an user |      |x   |   |   |   |   |   |   |   |   |
[WHOWAS](WHOWAS)   | show information about last userhost etc.|      |(x)   |x   |x   |   |   |   |   |   |   |
[ZLINE](TKL)    |ban an ip from the server         |      |   |x   |x   |   |   |   |   |   |   |