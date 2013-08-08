command | `/admin <server>`
--------|------------------
function| m_admin ([s_serv.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_serv.c#L2038))
token   | @

### description
* Returns administrative info like name, email adress, location of the given `<server>` as configured in A:line of [ircd.conf](ircd.conf). 
* If no `<server>` is given, it returns the info of the current server.

### numeric replies
256: `Administrative info about <server>`  
257: `location`  
258: `name`  
259: `email`  

* Returns 423, if no administrative info is available: `No administrative info available`