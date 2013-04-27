command     | `/privmsg [<#channel> or <@#channel> or <@+#channel> or <@%#channel> or <nick>] <message>`
------------|---------------------------------------------
function    | m_private (user.c) calls m_message
token       | `!`

### description
* sends a message to a user or to a channel
* `<@#channel>:` send a message to all channeloperators
* `<@%#channel>:` send a message to all channelhalfoperators
* `<@+#channel>:` send a message to all voiced users on the channel
* returns an error when
 * you send a message to a +m channel and have no voice -> `You need voice (+v)`
 * you send a message to a +n channel you are not on -> `No external channel messages` NOTE: as a netadmin you can send messages even to a +n channel
 * you send a message to a +c channel that contains color codes -> `Color is not permitted`
 * you send a message to a channel your a on and banned -> `You are banned`
 * you send a CTCP request to a +C channel -> `CTCP is not permitted`
 * you send a message to a +W channel and your message matches an entry of the bad word list -> `You wrote a bad word`
 * you send a message to a +Y channel where you joined invisible (ircops) -> `revealprotection`
 * you send a message to a user while you have +p set -> `You don't want private messages, why trying to send some?` NOTE: does not apply to opers
 * you are part of a community with umode +P set and try to send a message to a user outside the community NOTE: does not apply to opers
 * 