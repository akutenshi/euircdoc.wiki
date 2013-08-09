command | `/chghost <nick> <hostname>`
--------|------------------
function| m_chghost ([s_unreal.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_unreal.c#L157))
token   | AL

### description

* Change an other users hostname. Unsurprisingly you need ircop privileges for this or more specifically server admin (+A) or netadmin (+N) privileges.
* Send a notice to &OPERMODES: `<nick> changed the virtual hostname of <nick> (<user>@<host>) to be <new host>`
* There are some error replies:
 * Parameters are < 2: `*** /ChgHost syntax is /ChgHost <nick> <newhost>`
 * Second parameter has less than 1 char: `*** Write atleast something to change the host to!`
 * Second parameter has more chars than the max allowed host lengh (defined in [ircdconfig.h](https://github.com/akutenshi/euircd/blob/master/include/ircdconfig.h) (HOSTLEN)) `*** ChgHost Error: Too long hostname!!`
 * Same rules for all hostnames: `*** /ChgHost Error: A hostname may contain a-z, A-Z, 0-9, '-' & '.' - Please only use them`

### numeric replies

* 401 Cannot find target `<nick>`: `:No such nick/channel`