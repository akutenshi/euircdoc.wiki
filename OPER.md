command | `/oper <nickname> <password>`
--------|----------------------------
function| m_oper (s_user.c)
token   | ;

### description
* Gives an user irc operator privileges. You have to specify a nickname and a password. The nickname need not to be the same as your actual nickname. Nickname and password have to match an o:line entry in [ircd.conf](IRCDCONF).
* Every attempt on this command will be logged. Notices will be send to &NOTICES.
 * Failed notice: `Failed OPER attempt by <nick> (<ident>@<host>)`
* Based on the parameters in the o:line you will get several modes. See table below

o:line  AccessFlag| set [usermodes](mode#usermodes) | access to | &NOTICE
------------------|---------------------------------|-----------|--------
o                 | +ohws
O                 | +ohws
a(aO)                | +Ohws (+owhsa)
A(AO)                | +Ohws (+oAhws)
C(CO)                 | +Ohws (+owhsAC)
N(NO)                | +Owhs (+owhsN)
H                 | +Owhs
W                 | +OwhsW
D                 | 
  