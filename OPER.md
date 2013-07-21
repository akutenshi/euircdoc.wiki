command | `/oper <nickname> <password>`
--------|----------------------------
function| m_oper (s_user.c)
token   | ;

### description
* Gives an user irc operator privileges. You have to specify a nickname and a password. The nickname need not to be the same as your actual nickname. Nickname and password have to match an o:line entry in [ircd.conf](ircd.conf).
* Every attempt on this command will be logged. Notices will be send to &NOTICES.
 * Failed notice: `Failed OPER attempt by <nick> (<ident>@<host>)`
* Based on the parameters in the o:line you will get several modes. See table below


o:line  AccessFlag| set [usermodes](mode#usermodes) | access to  | &NOTICE
------------------|---------------------------------|-----------|--------
starts with o     | +Ohws  | /[DIE](DIE), /[GLINE](GLINE), /[GZLINE](GZLINE), /[REHASH](REHASH) (local), /[CONNECT](CONNECT) (local), /[KILL](KILL)                        | `<nick> (<user>@<host>)` `is now a local operator (o)`
starts with O     | +ohws  | /[CHGHOST](CHGHOST), /[CHGIDENT](CHGIDENT), /[REHASH](REHASH) (local), /[CONNECT](CONNECT) (any server), /[GLOBOPS](GLOBOPS), /[HASH](HASH), /[HTM](HTM)                       | `<nick> (<user>@<host>)` `is now an operator (O)`
aO                | +owhsa |                   | `<nick> (<user>@<host>)` `is now a services admin (a)`
AO                | +oAhws | /[ADDLINE](ADDLINE) (local)| `<nick> (<user>@<host>)` `is now a server admin (A)` 
CO                | +owhsAC |  |`<nick> (<user>@<host>)` `is now a co administrator (C)` 
NO                | +owhsN | /[REHASH](REHASH) (any server), /[ADDLINE](ADDLINE) (any server)| `<nick> (<user>@<host>)` `is now a network administrator (N)`
H                 | additional flag to set an operhost like `@ircop.euirc.net` |  |
W                 | +W
D                 | +1 | /[TKL](TKL), 
  
