command | `/pong <origin> <destination>`
--------|--------------------------------
function| m_pong (s_user.c)
token   | 9

### description
* This command sends an answer to the ping request. Normally used by irc clients to answer on servers ping requests. 

### numeric replies
* Returns 409, if you do not specify an origin: `:No origin specified`
* Returns 402, if the destination can not reached: `:No such server`