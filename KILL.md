command | `/kill <nick>[,<nick2>,<nick3>,...] <reason>`
--------|-------------------------
function| m_kill
token   | .

### description
* Disconnects one ore more user(s) from irc by sending a [quit](QUIT) to the server for the user(s), where he/they are on.
* replaces quit message with `[server] Local kill by <nick> (<reason>)` for local kill and `Killed (<nick>(<reason>))` for remote kill.  
* You need at least local irc operator privileges to use this command
* Sends a local notice &KILLS: `Received KILL message for <nick>!<user>@<host> from <sendernick> Path: <inpath>!<path>`

### numeric replies
* Returns 461, if no target <nick> is given: `:Not enough parameters`
* Returns 481, if you do not have the right privileges: `:Permission Denied- You do not have the correct IRC operator privileges`
* Returns 401, if victim is not found: `:No such nick/channel`
* Returns 483, if you try to kill a server: `:You cant kill a server!`
* Returns 485, if you try to kill a service and you are not a netadmin or ulined: `:Cannot kill protected user <nick>.`

	/