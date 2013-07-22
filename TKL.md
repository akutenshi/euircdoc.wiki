command | `/TKL <+/-> <type> <user> <host> <setby> (<expire_at> <set_at> <reason>)`
--------|----------------------------------------------------------------
function| m_tkl (s_kline.c)
token   | BD

### description
* tkl is short for "time kline layer"
* Only servers, Agents (u[mode](MODE#usermodes) +Z) and Coders (u[mode](MODE#usermodes) +1) may use this command. Does NOT return an error if you are not permitted to use this command.
* The last 3 parameters are only used for adding (+) lines.
* You may add/remove **G:lines, Z:lines, z:lines** and **klines** to/from servers RAM. These lines are temporary. Put simply, the server does not remember these lines but get glines and gzlines from other servers on the network after reboot. **These lines prevent matching users from connecting to IRC.**  
* You also may add **Q:lines** and **D:lines** via this command.

* If you are any kind of oper (global or local oper), you may show some stats from global lines like g:lines (G), Z:lines (Z), Q:lines (Q), local z:lines (z), local k:lines (k) and D:lines (D). The reply is similar to /[STATS](STATS) command, but does not send any notices to &channels. Command is `/TKL ? <type>`. Leave '<type>' blanc for getting a reply of all G,Z,Q and D lines.

### types
* All of these types call the function m_tkl_ui
* Any kind of oper are allowed to use the following commands.
* The function m_tkl_ui is designed to make it easier to add or remove *lines. Calls the function m_tkl.
* While m_tkl need at least 8 parameters, the following commands only need 4.

type | command                              | function | token | range | example
-----|--------------------------------------|----------|-------|-------|----------------------
G    | `/gline (-)<param> <time> :<reason>` | m_gline  | }     | global| `/gline *@myhost.com 1d :nothing` `/gline ident@* 1d :just a troll` `/gline *@*.myhost.com 86400 :another reason` `/gline *@127.0.0.1 86400 :nothing to say` `/gline ident@127.0.0.1 300 bot`
Z    | `/gzline (-)<param> <time> :<reason>`| m_gzline | BR    | global| `/gzline *@127.0.0.1 1d :nothing`
k    | `/kline (-)<param> <time> :<reason>` | m_kline  | W     | local | `/kline *@myhost.com 1d :nothing`
z    | `/zline (-)<param> <time> :<reason>` | m_zline  | q     | local | `/zline *@127.0.0.1 1d :nothing`

