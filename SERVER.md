command | `/server <servername> <serverinfo>`
--------|-----------------------
function| m_server
token   | '

### description
* This command is used among other things by servers to link to the IRC network.
* Returns error, if no `<servername>` is given: `ERROR :No servername`
* If an already as a person registered client send this command it returns an error to it and sends a notice &LOCAL: `User <nick> trying to become a server <servername>`