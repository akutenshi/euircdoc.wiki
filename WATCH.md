commands | `/watch +<nick1> +<nick2> +<nick3>` / `/watch <parameters for listing>`
---------|-------------------------------------------------------------
function | m_watch (s_serv.c)
token    | `

### description
* Provides notify lists for you. Some clients send `/watch L` on connect to reply who is online from your notify list.
* Add a nick to the list with `/notify +<nick>`, delete with `/notify -<nick>`
* You can add as many entries as you want till the limit defined in [ISUPPORT](ISUPPORT) WATCH

### Lists

`<parameter>` | description
--------------|------------
no param      | returns online users on the watch list
L             | returns the status online/offline 
S or s        | returns status of the watchlist (how many entries and how many are on right now)
C or c        | clears the watchlist

### numeric replies
* Returns 512, if you add an entry while the maximum limit is reached: `:Maximum size for WATCH-list exceeded`
* Returns 604, if an user on the list is online: `:is online`
* Returns 605, if an user on the list is offline: `:is offline`
* Returns 602, if you delete an user from the list: `:stopped watching`
* Returns 603 on `/watch S` request: `:You have <count> and are on <count> WATCH entries`
* Returns 607 when all entries are listed: `:End of WATCH <parameter>`
* Returns 606 at the beginning of the list: `:<parameter>`
