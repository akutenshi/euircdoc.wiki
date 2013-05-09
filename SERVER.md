command | `/server <servername> <serverinfo>`
--------|-----------------------
function| m_server
token   | '

### description
* This command is used among other things by servers to link to the IRC network.
* Returns error, if no `<servername>` is given: `ERROR :No servername`
* If servname contains no ".", it returns an error to the client: `ERROR :Bogus server name (<servername>)`
* If an already as a person registered client send this command it returns an error to it and sends a notice &LOCAL: `User <nick> trying to become a server <servername>`
* Sends notice to &SERVER, if no or an erroneous  N:line in ircd.conf for the server given: `Access denied (No N line) <servername>` and `ERROR :No Access (No N line) <servername>` and quits the client with message: `No N line` 
* If client sends a bad password (as defined in N:line), it returns an error to it: `ERROR :No Access (passwd mismatch) <servername>`, sends a notice to &SERVER: `Access denied (passwd mismatch) <servername>` and quits the client with message: `Bad Password`