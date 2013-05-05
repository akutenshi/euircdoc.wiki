command | `/part <#channel>(,<#channel2>,<#channel3>,...) <comment>`
--------|-----------------------------
function| m_part (channel.c)
token   | D

### description

* Removes you from a channel. You can give a comment to take along 
* You can part more than one channel at the same time -> `/part #channel1,#channel2,... <comment>`. To part all your channels at the same time you may use /[join](JOIN) 0
* Strips the comment away when your lifetime on the channel is shorter than 60 seconds to prevent from flood and spam
* Strips the comment away when the channel you part from has [mode](MODE#channelmodes) +c set
* Strips color codes away from the comment when the channel you part from has [mode](MODE#channelmodes) +S set
* returns error when no #channel is given or #channel does not exist. 
* sends a part message to the clients on the channel -> `<nick>!<user>@<host> PART <#channel> :<comment>`
  * hides these messages when channel [mode](MODE#channelmodes) +Y