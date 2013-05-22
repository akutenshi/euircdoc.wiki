command | `/away <comment>`
--------|------------------
function| m_away (s_user.c)
token   | 6

### description
* Allows you to set yourself as being away.
* Adds a line to /[whois](WHOIS): `<nick> is away: <comment>`
* If no `<comment>` is given you will be marked as not away.

### numeric replies
* Returns 306: `:You have been marked as being away`
* Returns 305, if you do not provide a message: `:You are no longer marked as being away`
