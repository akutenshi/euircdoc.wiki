command | `/join <mode> <#channel> [<channelpassword>]`
--------|--------------------------------------------
function| m_join (channel.c)
token   | C

### description
* joins you to a channel
* oper only: `<mode>`
 * -f bypass all limits that prevent you from joining the channel like chmodes +i,+b,+l
 * -s join with special rights. Grants you greater than founder access (Prefix ".")
 * -i joins you invisible and hides you from nicklist. You cannot write messages to the channel while you are invisible.
 * -u <nickname> joins you to all the channels "nickname" is on. 
 * you can combine these modes except s with i 