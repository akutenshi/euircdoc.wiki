command | `/addline <parameter>`
--------|------------------------
function| m_addline ([s_serv.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_serv.c#L1910))
token   | z

### description
* Adds a line to [ircd.conf](IRCDCONF)
* You need at least server admin or net admin privileges
* Returns what you wrote: `*** Wrote (<parameter>) to ircd.conf`  

Example for an O:line added by this command:  
`# Added by <nick>!<user>@<host>`  
`O:*:{sha1}2852d92739fa689m445f87da812676190dc1a168:nick:NOAaoWH:666`

### numeric replies
* Returns 461, if no `<parameter>` is given: `Not enough parameters`