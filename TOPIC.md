command | `/topic <#channel> <topic>`
--------|----------------------------
function| m_topic (channel.c)
token   | `)`

### description
* Changes the topic of the channel. 
* When channel [mode](MODE#channelmodes) +t set, only channel halfops, admins, ops, founder, ulined services and opers can set the topic.
* You can set the same topic for more than one channel at the same time. You must have at least channel halfop privileges on each channel or be an oper. -> e.g.: `/topic <#channel1>,<#channel2>,... <topic>`
* adds time stamp and nick 
* Unless you are not a server or ulined service you have to be on the channel to change/set the topic.Otherwise it returns an error.
* Shows the topic of the channel when no `<topic>` is given
* When you are an oper and set the topic while you have not at least channelhalfop privileges on the channel a notice will be send to &OPERMODES `OperTopic [IRCop: <nick>] - [Channel: <#channel>] - [Topic: <topic>]`
* You cannot set a topic while your connection is restricted (u[mode](MODE#usermodes) +R)