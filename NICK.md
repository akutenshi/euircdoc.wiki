command |  `/NICK <newnick>`
--------|-------------------
function| m_nick (s_user.c)
token   | `&`


### description: 
 * changes your nickname. 
 * sends a message to channels where the user is on that he changes his nick
 * also a part of the [logon process](LOGON)
 * returns an error when
  * nickname matches a Q:line and you have not the right privileges to use it -> `<nick> Erroneous Nickname: <reason>`  
  * no nick is given -> `/nick: insufficient parameters`
  * nickname contains illegal characters. Allowed are: 0-9,a-z,A-Z,-,[,],\,`,^,{,} nick MUST start with a lower case or upper case letter
  * the new nickname is a community nick -> `<nick> Erroneous Nickname: reserved for <name> community`
  * the nickname matches the name of a server
  * you try to change your nickname while you are on a channel you are banned, where chmode +N is set or umode +R or +n are set
  * 