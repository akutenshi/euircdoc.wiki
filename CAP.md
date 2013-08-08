command | `/cap <parameters>`
--------|--------------------
function| m_cap ([s_serv.c](https://github.com/akutenshi/euircd/blob/master/euircd/s_serv.c#L2529))
token   | BT

### description
* Client may request some additional capabilities with this command.
* This command is a part of (and can only used during) the [logon](LOGON) process
* Supports LS,ACK,NAK and END
* Further information about capabilies [http://www.leeh.co.uk/draft-mitchell-irc-capabilities-02.html](http://www.leeh.co.uk/draft-mitchell-irc-capabilities-02.html)

### Available capabilities on euIRCnet
* namesx (multi-prefix)
* usercolor
* starttls