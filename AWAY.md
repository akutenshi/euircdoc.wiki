command | `/away <commend>`
--------|------------------
function| m_away (s_user.c)
token   | 6

### description
* Allows you to set yourself as being away. 
* Adds a line to /[whois](WHOIS): `<nick> is away: <commend>`
* If no <commend> is given you will be marked as unaway.

### numeric replies
* 
* Returns 306: `:You have been marked as being away`
* Returns 305, if you do not provide a message: `:You are no longer marked as being away`
