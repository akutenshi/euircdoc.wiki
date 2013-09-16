command | `/close`
--------|------------------
function| m_close ([s_serv.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_serv.c#L2644))
token   | Q

### description

* Close all unknown connections on local server. This command has no parameters so you only may use this on the server you are connected to. 
* You need ircop privileges.
* Unknown connections are those, which are in connect process and have no /[user](user), /[nick](nick) or /[server](server) command send yet.
* Calls the function exit_client() and send `oper closing` as quit message to those clients, which are affected.
* Send a notice to all operators `<nick>!<user>@<host> closed <number of> unknown connections`