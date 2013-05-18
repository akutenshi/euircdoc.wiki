command | `/samode <#channel> <modes> <options>`
--------|----------------------------------------
function| m_samode (channel.c) -> calls do_mode
token   | e

### description
* With this command you can set various [channelmodes](MODE#channelmodes) without any privileges on the channel like halfop, op, admin or founder.
* You need at least global irc operator privileges (+o) to user this command
* Sends a notice to &OPERMODES: `<nick> sets mode [<modes> <options>] on channel <#channel>`
* You cannot user this command on a channel where you have invisible joined (/[join](JOIN) -i)

### numeric replies
* Returns 481, if you are not a global irc operator: `Permission Denied- You do not have the correct IRC operator privileges`
* Returns 461, if you do not specify a channel name AND modes: `Not enough parameters`