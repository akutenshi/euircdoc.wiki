command | `/protoctl <option>`
--------|------------
function| m_protoctl (s_serv.c)
token   | _

### description
* This command is a part of [logon](LOGON) process. Client uses this command to tell the ircd what options the ircd supports are supporting by the client. e.g.: NAMESX
* returns error, if you try to use this command after logon process is already done: `ERROR :Already got a PROTOCTL from you.`