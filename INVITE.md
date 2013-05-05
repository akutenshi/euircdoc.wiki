command | `/invite <nick> <#channel>`
--------|----------------------------
function| m_invite (channel.c)
token   | *

### description
* Invites an user to join a channel.
* Send a notice to all user on the channel when channel is invite only ( ch[mode](MODE#channelmodes) +i) `@<#channel>- <nick> invited <targetnick> into the channel.`
* Only at least channel halfoperator can invite users on a +i channel
* You can only invite users, who are not already on the channel.
* You can invite banned users to make them able to join
