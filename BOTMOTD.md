command | `/botmotd <server>`
--------|----------
function| m_botmotd ([s_serv.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_serv.c#L2529))
token   | BF

### description
* Returns the bot message of the day (motd) from `<server>` of, if not given, from the server you are connected to.
* Reads the content from bot.motd
* Returns an error when no bot.motd found: `BOTMOTD File not found`
* Output:
 * `- <server> Bot Message of the Day -`
 * `content from bot.motd`
 * `End of /BOTMOTD command.`
