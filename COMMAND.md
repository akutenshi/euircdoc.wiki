### Overview of known euircd commands
* unr = unregistered; u = user; Serv = server; D = developer; S = service; Z = agent; N = netadmin; a = services admin; A = server administrator; o = global irc operator; O = local irc operator

command  |   descr                                 |  unr | u | O | o | A | a | N | Z | S | D | Serv   
---------|-----------------------------------------|------|---|------|---|---|---|---|---|---|---|---
[ADMIN](ADMIN)    |                                |      |x  |      |   |   |   |   |   |   |   |
[ADDLINE](ADDLINE)  |                              |      |   |      |x   |   |x   |   |   |   |   |
[AWAY](AWAY)     | mark user as being away         |      |x   |      |   |   |   |   |   |   |   |
[BOTMOTD](BOTMOTD) |                               |      |x   |      |   |   |   |   |   |   |   |
[CAP](CAP)      |                                  |      |x   |      |   |   |   |   |   |   |   |
[CHANSERV](SERVICES) | alias for sending messages to chanserv |      |x   |      |   |   |   |   |   |   |   |
[CHGHOST](CHGHOST)  |                              |      |   |      |x   |   |   |   |   |   |   |
[CHGIDENT](CHGIDENT) |                | opers
[CLOSE](CLOSE)    |                |
[COMMUNITY](COMMUNITY) |                | 
[CONNECT](CONNECT)  |                |
[CS](SERVICES)       | alias for sending messages to chanserv | users
[DIE](DIE)      |                |
[DNS](DNS)      |                |
[ERROR](ERROR)   * |                |
[GLINE](TKL)    |ban a host from the network | opers
[GLOBOPS](GLOBOPS)  |                |
[GZLINE](TKL)   |ban an ip from the network | opers
[HASH](HASH)     |                |
[HELPSERV](SERVICES) |                | users
[HTM](HTM)      |                |
[IDENTIFY](IDENTIFY) |                | users
[INFO](INFO)     |                | users
[INVITE](INVITE) *  | invite user to channel |  see description
[ISON](ISON)     | is online? | users
[JOIN](JOIN)  *  | join a channel |  users
[KICK](KICK)     | kick user from channel |  channel halfop
[KILL](KILL)     | quit user from irc | ircops
[KLINE](TKL)    |ban a host from the server| opers
[KNOCK](KNOCK)    |                | users
[LAG](LAG)      |                |
[LICENSE](LICENSE)  |                | users
[LINKS](LINKS)    |                | users
[LIST](LIST)     | list channels | users
[LOCOPS](LOCOPS)   |                |
[LUSERS](LUSERS)   |                | users
[MAN](MAN)      |                | users
[MAP](MAP)      |                | users
[MEMOSERV](SERVICES) |alias for sending messages to memoserv| users
[MKPASSWD](MKPASSWD) |                |
[MODE](MODE) *    | set modes | see description  
[MOTD](MOTD)     |                | users
[MS](SERVICES)       | alias for sending messages to memoserv| users
[NAMES](NAMES)    | list users on a channel| users
[NETINFO](NETINFO)  |                |
[NICK](NICK) * | set nickname |  users
[NICKSERV](SERVICES) |alias for sending messages to nickserv| users
[NJOIN](NJOIN)    |                |
[NOTICE](NOTICE) *  | send messages |  users
[NS](SERVICES) |alias for sending messages to nickserv| users
[OPER](OPER)     |                | users
[OPERMOTD](OPERMOTD) |                | opers
[OPERSERV](SERVICES) |alias for sending messages to operserv| opers
[PART](PART)   *  | leave a channel  |  users
[PASS](PASS)     |                | users
[PING](PING)     | ping user / server | users
[PONG](PONG)     | response to ping | users
[PRIVMSG](PRIVMSG) * | send messages  |  users
[PROTOCTL](PROTOCTL) | tells the ircd what the client supports | users
[QUIT](QUIT)  *   | disconnects you from irc |  users
[REHASH](REHASH)   |                | 
[RESTART](RESTART)  |                |
[RULES](RULES)    |                | users
[SAJOIN](SAJOIN)   |force an user to join a channel| services admin
[SAMODE](SAMODE)   |                | opers
[SDESC](SDESC)    |                |
[SETHOST](SETHOST)  |change host| opers
[SETIDENT](SETIDENT) |change ident| opers
[SETNAME](SETNAME)  |change real name| users
[SERVER](SERVER)   | used by servers to connect | servers
[SERVICES](SERVICES) |alias for sending messages to chanserv/nickserv| users 
[SESSION](SESSION)  |                |
[SETCOLOR](SETCOLOR) |                | users
[SGF](SGF)      |                |
[SILENCE](SILENCE)  |                | users
[SMODE](SMODE)    |                |
[SQLINE](SQLINE)   |                |
[SQUIT](SQUIT) *   |                | opers
[STATS](STATS)    |                | see description
[STATSERV](STATSERV) |                | users
[SUMMON](SUMMON)   |                |
[SVS2MODE](SVS2MODE) |                | 
[SVSJOIN](SVSJOIN)  |                |
[SVSFLINE](SVSFLINE) |                |
[SVSKILL](SVSKILL)  |                |
[SVSMODE](SVSMODE)  |                |
[SVSNICK](SVSNICK)  |                |
[SVSPART](SVSPART)  |                |
[SVSUNBAN](SVSUNBAN) |                |
[SWHOIS](SWHOIS)   |set/change swhois| Services / Servers
[TIME](TIME)     |                | users
[TKL](TKL)      | Service function for timed *:lines  | opers
[TLINE](TLINE)    |                |
[TLSINFO](TLSINFO)  |                | users
[TOPIC](TOPIC)  *  |  set topic of a channel |  channel halfop
[TRACE](TRACE)    |                |
[TSCTL](TSCTL)    |                |
[UNSQLINE](UNSQLINE) |                |
[USER](USER)     | tells the ircd who you are | users
[USERHOST](USERHOST) | returns the userhost | users
[USERS](USERS)    |                | users
[VERSION](VERSION)  |                | users
[WALLOPS](WALLOPS)  | send notice to +w users |  opers
[WATCH](WATCH)    | notify list | users
[WEBIRC](WEBIRC)   |                |
[WHO](WHO)      | list users | users
[WHOIS](WHOIS)    | show some information about an user | users
[WHOWAS](WHOWAS)   | show information about last userhost etc.| users
[ZLINE](TKL)    |ban an ip from the server | users