command | `/server <servername> <serverinfo>`
--------|-----------------------
function| m_server
token   | '

### description
* **This command is used among other things by servers to link to the IRC network.**
* Returns error, if no `<servername>` is given: `ERROR :No servername`
* If servname contains no ".", it returns an error to the client: `ERROR :Bogus server name (<servername>)`
* If an already as a person registered client send this command it returns an error to it and sends a notice &LOCAL: `User <nick> trying to become a server <servername>`
* Sends notice to &SERVER, if no or an erroneous  N:line in ircd.conf for the server given: `Access denied (No N line) <servername>` and `ERROR :No Access (No N line) <servername>` and quits the client with message: `No N line` 
* If client sends a bad password (as defined in N:line), it returns an error to it: `ERROR :No Access (passwd mismatch) <servername>`, sends a notice to &SERVER: `Access denied (passwd mismatch) <servername>` and quits the client with message: `Bad Password`
* If client tries to connect as a server, that is already linked, it returns an error `ERROR :Server <servername> already exists from <from>`, send a notice to &SERVER: `Link <servername> cancelled, server <host> already exists from <from>` and quits the client with message: `Server Exists`
* Returns an error, if the server tries to use the same name as a person: `ERROR :Nickname <name> already exists!`, sends a notice to &SERVER `Link <path> cancelled: Server/nick collision on <host>`, send a notice to opers: `Link <inpath> cancelled: Server/nick collision on <host>` and quits the client with message: `Nick as Server`
* **Servers also inform other servers about linked servers to them via this command.** Returns an error when no `<serverinfo>` is given: `ERROR :No server info specified for <name>`
* Servers configured as a leaf return an error to clients, which want to connect as server: `ERROR :Leaf-only link, sorry.` and send a notice to &SERVER: `Leaf-only link <server>-><target> - Closing` then quit the client with `Leaf Only`
* A non-hub configured server sends a notice to &SERVER `Non-Hub link <name> introduced <host>(*).` when an other server tries to connect and there is already a connection. Quits the client with: `Too many servers`
* If a Q:lined server tries to connect, it will quit with `Q-Lined Server`
* 


