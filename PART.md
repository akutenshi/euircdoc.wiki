command | `/part <#channel> <message>`
--------|-----------------------------
function| m_part (channel.c)
token   | D

### description

* Removes you from a channel. You can give a message to take along 
* Strips the message away when your lifetime on the channel is shorter than 60 seconds to prevent from flood and spam
* Strips the message away when the channel you part from has (mode)[MODE#channelmodes] +c set
* Strips color codes away from the message when the channel you part from has (mode)[MODE#channelmodes] +S set