commands | `/watch +<nick1> +<nick2> +<nick3>` / `/watch <parameters for listing>`
---------|-------------------------------------------------------------
function | m_watch (s_serv.c)
token    | `

### description
* Provides notify lists for you. Some clients send `/watch L` on connect to reply who is online from your notify list.

### Lists

`<parameter>` | description
--------------|------------
no param      | returns online users on the watch list
L             | returns the status online/offline 
S or s        | returns status of the watchlist (how many entries and how many are on right now)
C or c        | clears the watchlist
