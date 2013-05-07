command | `/ping <origin> <destination>`
--------|---------------
function| m_ping (s_user.c)
token   | 8

### description
* Sends a ping request.
* Causes the server sending a pong.

### numeric replies
* Returns 409, if you do not specify an origin: `:No origin specified`
* Returns 402, if the destination can not reached: `:No such server`