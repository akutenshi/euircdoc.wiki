command | `/user <name> <client host> <server host> <real name>`
--------|--------------------------------------------------------
function| m_user (s_user.c)
token   | %

### description
* Tells the ircd who you are :-)
* Part of [logon](LOGON) process
* If the connecting client is a server and not enough parameters are given, a notice will be send to &NOTICE `bad USER param count for <nick> from <clientname>`
* Sets u[mode](MODE#usermodes) +ix, if connecting client is not a server


### numeric replies
* Returns 461, if not enough parameters are given: `%s :Not enough parameters`
* Returns 462, if you send this command a second time: `:You may not reregister`
