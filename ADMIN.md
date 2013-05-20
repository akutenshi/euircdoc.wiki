command | `/admin <server>`
--------|------------------
function| m_admin (s_serv.c)
token   | @

### description
* Returns administrative Info like name, e-mail adress, location of the given `<server>` as configured in A:line of [ircd.conf](IRCDCONF). 
* If no `<server>` is given, it returns the info of the server you are connected to.

### numeric replies
256: `Administrative info about <server>`  
257: `location`  
258: `name`  
259: `email`  

* Returns 423, if no administrative info is available: `No administrative info available`