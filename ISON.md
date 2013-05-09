command | `/ison <nick>[ <nick2> <nick3> ...]`
--------|-------------------------------------
function| m_ison 
token   | K

### description
* Returns a list of nicks out of the space separated nicks provided to the command of which are connected to IRC at the time the command is issued.

### numeric replies
* Returns 461, if less than 1 <nick> is given: `:Not enough parameters`