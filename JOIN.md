command | `/join <mode> <#channel>(,<#channel2>,...) [<channelpassword>,<channelpassword2>,...]`
--------|--------------------------------------------
function| m_join (channel.c)
token   | C

### description
* joins you to a channel. You can join more than one channel at the same time by using , -> `/join #channel1,#channel2 etc...`. If more than one channel has a key you can give these keys separated by comma: e.g. `/join #channel1,#channel2,#channel3 key1,0,key3` -> channel1 has key1, channel2 has no key, channel3 has key3
* send a join message to all clients on the channel -> `<nick>!<user>@<host> JOIN :<#channel>` (hide this message when channel [mode](MODE#channelmodes) +Y is set.)
* oper only: `<mode>`
 * `-f` bypass all limits that prevent you from joining the channel like chmodes +i,+b,+l (except something like +A ;-) ). Does not work on an oper-only channel (+O) while you are banned from.
 * `-s` join with special rights. Grants you greater than founder access (Prefix ".")  
Notice will send to &OPERMODES -> `<nick> joined <#channel> as services-admin`
 * `-i` joins you invisible and hides you from nicklist. You cannot write messages to the channel while you are invisible. `<#channel> Cannot send to channel (revealprotection)`  
Notice will send to &OPERMODES -> `<nick> invisible joined <#channel>`
 * `-u <nickname>` joins you to all the channels "nickname" is on. Notice will send to &OPERMODES -> `<nick> used join2user on <targetnick>`
 * you can combine these modes except s with i 
* special: `/join 0` parts you from all the channels you are on -> part message is: `Left all channels` (hide this message when channel [mode](MODE#channelmodes) +Y is set.)
* By joining a previously non-existent channel and your connection is not restricted (+R) you gain channel operator status 
* You cannot create a channel on a single server (maybe caused during a netsplit) when you are not an oper. Returns error: `<#channel> :Nick/channel is temporarily unavailable`
* You may join as many channels as you want till the limit defined in [ISUPPORT](ISUPPORT) MAXCHANNELS (does not apply to opers and users with u[mode](MODE#usermodes) flag Z set)
* 