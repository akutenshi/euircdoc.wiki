command | `/invite <nick> <#channel>`
--------|----------------------------
function| m_invite (channel.c)
token   | *

### description
* Invites an user to join a channel.
* Only at least channel halfoperator can invite users on a +i channel
* Only at least channel operator can invite banned (+b) users on a +i channel
 * Send a notice to all user on the channel when channel is invite only ( ch[mode](MODE#channelmodes) +i), the invited user is banned or a limit is reached (ch[mode](MODE#channelmodes) +l) and the user, who invites, is at least channel operator or an ulined service: `@<#channel>- <nick> invited <targetnick> into the channel.`
* You can only invite users, who are not already on the channel.
* You cannot use this command while your connection is restricted (u[mode](MODE#usermodes) +R)
* You can invite banned users to make them able to join
* Client sends the following line to server: `INVITE <nick> <#channel>`, which the server replies with:
 * success: `341 <sendernick> <receivernick> <#channel>`
 * fail: `443 <sendernick> <receivernick> <#channel> :is already on channel`

