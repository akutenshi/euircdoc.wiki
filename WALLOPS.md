command | `/wallops <message>`
--------|-----------
function| m_wallops (s_serv.c)
token   | =

### description
* Sends message to users with u[mode](MODE#usermodes) +w
* Only any kind of operator can send those messages.

### numeric replies
* returns 461, if no message is given: `:Not enough parameters` 
* returns 481, if you are not an irc operator: `:Permission Denied- You do not have the correct IRC operator privileges`