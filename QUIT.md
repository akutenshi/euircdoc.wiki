command | `/quit <message>`
--------|------------------
function| m_quit (s_user.c)
token   | ,

###  description

* This command disconnects you from irc. 
* You can give a `<message>` to take along 
* When your lifetime on irc is shorter than 60 seconds your quit message will be `Life is too short...`
* When your quit message contains color codes and you are on a +c or +S channel the message will replaced with `Life is too colorful...`
* The quit message can also be modified by things like [gline](GLINE), [kline](KLINE) and [kill](KILL).