command | `/whois (<server>) <nick>`
--------|---------------------------
function| m_whois 
token   | #

### description
* Shows some information about an user or server
* With u[mode](MODE#usermodes) + W set, you get a notice if someone does a /whois on you: `*** <nick> (<ident>@<host>) did a /whois on you.`
* If you specify the `<server>` parameter, the server the user is on will be asked for the information (formally known as "remote whois")
* wildcards `?` and `*` are available
* Rules' established for sending a WHOIS reply:
 * only allow a remote client to get replies for local clients if wildcards are being used
 * if wildcards are being used do not send a reply if the querier is not any common channels and the client in question is invisible and wildcards are in use (allow exact matches only)
 * only send replies about common or public channels the target user(s) are on
* The /whois output is a collection of some numeric replies. See table below

### numeric replies

numeric |line                             | cause                                 | visible for
--------|---------------------------------|---------------------------------------|-------------
311 | `<nick> <user> <host> * :<real_name>` | common  | users
379 | `<nick> <nick> is using modes +<modes>` | common | opers
378 | `<nick> <nick> :is connecting from *@<host> [<ip>]` | common | opers / yourself
671 | `<nick> <nick> :is using a secure connection (cert/ssl)` | u[mode](MODE#usermodes) +T | users
307 | `<nick> <nick> :is a registered nick` | services registered nick | users
319 | `<nick> <nick> :<channel list>` | common | users (hidden channels visible for opers)
312 | `<nick> <server> :<server_info>` | common | users
313 | `<nick> <nick> :<privileges>` | u[mode](MODE#usermodes)s: +O, +o, +A, +C, +N, +S, +Z, +a, +1 and NOT +H | users 
310 | `<nick> <nick> : is available for help` | u[mode](MODE#usermodes) +h and NOT away | users
301 | `<nick> <nick> : <awaymessage>` | user is away | users
320 | `<nick> <nick> : <custom text>` | swhois set | users
317 | `<nick> <nick> <idle sec> <signon sec> :seconds idle, signon time` | common | users
318 | `<nick> <nick> :End of /WHOIS list.` | common | users
336 | `<nick> <nick> :is a <type> User (from: <source>)` | connection via java, websocket, webirc (source) | users / opers (get source additionally)
335 | `<nick> <nick> :is a **Bot** on euIRCnet` | u[mode](MODE#usermodes) +B | users
 | `<nick> <nick> :is a community user from: <community name>` | User is part of a community | users


* 313: is shown twice if +1 is set
* 313 and 310: are only shown if u[mode](MODE#usermodes) +H is NOT set
* 319: Channels with ch[mode](MODE#channelmodes) +s or +p set are shown to you if you are on this channel or you are an oper. If the user joined a channel via /join -i, the channel is shown with `-` präfix (visible for netadmin only) 
* 671: The usage of a certificate (cert) will only be shown on a **remote whois**

#### other numeric replies
* Returns 431 if you do not specify a nickname: `No nickname given`
* Returns 401 if nickname was not found: `No such nick/channel`
* Returns 318 at the end of whois listing: `End of /WHOIS list.`

 