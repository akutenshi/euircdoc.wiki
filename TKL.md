command | `/TKL <x/-> <type> <user> <host> <setby> <expire_at> <set_at> <reason>`
--------|----------------------------------------------------------------
function| m_tkl (s_kline.c)
token   | BD

### description
* tkl is short for "time kline layer"
* You may add/remove glines, zlines, gzlines and klines to/from servers RAM. These lines are temporary. Put simply, the server does not remember these lines but get glines and gzlines from other servers on the network after reboot.
....

### types
* All of these types call the function m_tkl_ui
* The function m_tkl_ui is designed to make it easier to add or remove *lines and it simply calls the function m_tkl.
* While m_tkl need at least 8 parameters, the following commands only need 4.

type | command                              | function | token | range | example
-----|--------------------------------------|----------|-------|-------|----------------------
G    | `/gline (-)<param> <time> :<reason>` | m_gline  | }     | global| `/gline *@myhost.com 1d :nothing` `/gline ident@* 1d :just a troll` `/gline *@*.myhost.com 86400 :another reason` `/gline *@127.0.0.1 86400 :nothing to say` `/gline ident@127.0.0.1 300 bot`
Z    | `/gzline (-)<param> <time> :<reason>`| m_gzline | BR    | global| `/gzline *@127.0.0.1 1d :nothing`
k    | `/kline (-)<param> <time> :<reason>` | m_kline  | W     | local | `/kline *@myhost.com 1d :nothing`
z    | `/zline (-)<param> <time> :<reason>` | m_zline  | q     | local | `/zline *@127.0.0.1 1d :nothing`

