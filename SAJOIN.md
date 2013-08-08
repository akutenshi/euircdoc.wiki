command | `/sajoin <nick> <#channel>`
--------|---------------------------
function| m_sajoin ([channel.c](https://github.com/akutenshi/euircd/blob/master/euircd/channel.c#L2235))
token   | AY

### description
* This command forces a client to join a channel
* Only service admins (u[mode](MODE#usermodes) +a) can use this command
* Does NOT return an error if you are not privileged.
* Sends a notice to &OPERMODES `<you> used SAJOIN to make <nick> join <#channel>`
* Victim gets a notice `*** You were forced to join <#channel>`
* Calls the function [m_join](JOIN) with all its restrictions for join. (E.g. you can not force an user to join a channel where he/she is banned and not invited etc. pp.)