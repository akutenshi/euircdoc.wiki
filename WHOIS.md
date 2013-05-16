command | `/whois (<server>) <nick>`
--------|---------------------------
function| m_whois 
token   | #

### description
* Shows some information about an user or server
* With u[mode](MODE#usermodes) + W set, you get a notice if someone does a /whois on you: `*** <nick> (<ident>@<host>) did a /whois on you.`
* The /whois output is a collection of some numeric replies. See table below

### numeric replies

numeric |line                             | cause                                 | visible for
--------|---------------------------------|---------------------------------------|-------------
311 | `<nick> <user> <host> * :<real_name>` | common  | users
379 | `<nick> <nick> is using modes +<modes>` | common | opers
378 | `<nick> <nick> :is connecting from *@<host> [<ip>]` | common | opers
671 | `<nick> <nick> :is using a secure connection (cert/ssl)` | u[mode](MODE#usermodes) +T | users
307 | `<nick> <nick> :is a registered nick` | services registered nick | users
319 | `<nick> <nick> :<channel list>` | common | users (hidden channels visible for opers)
312 | `<nick> <server> :<server_info>` | common | users
313 | `<nick> <nick> :<privileges>` | u[mode](MODE#usermodes)s: +O, +o, +A, +C, +N, +S, +Z, +a, +1 | users 
310 | `<nick> <nick> : is available for help` | u[mode](MODE#usermodes) +h | users
320 | `<nick> <nick> : <custom text>` | swhois set | users
317 | `<nick> <nick> <idle sec> <signon sec> :seconds idle, signon time` | common | users
318 | `<nick> <nick> :End of /WHOIS list.` | common | users

* 313 is shown twice if +1 is set

 