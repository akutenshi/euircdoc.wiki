command | `/TKL <x/-> <type> <user> <host> <setby> <expire_at> <set_at> <reason>`
--------|----------------------------------------------------------------
function| m_tkl (s_kline.c)
token   | BD

### description
* tkl is short for "time kline layer"
* You may add/remove glines, zlines, gzlines and klines to/from servers RAM. These lines are temporary. Put simply, the server does not remember these lines but get glines and gzlines from other servers on the network after reboot.
....






### gline
command | `/gline (-)<domain> <time> :<reason>`
--------|---------------------------------------
function| m_gline (s_kline.c) -> calls m_tkl_ui
token   | }


### gzline
command | `/gzline (-)<ip> <time> :<reason>`
--------|---------------------------------------
function| m_gzline (s_kline.c) -> calls m_tkl_ui
token   | BR

### kline (local)
command | `/gline (-)<domain> <time> :<reason>`
--------|---------------------------------------
function| m_kline (s_kline.c) -> calls m_tkl_ui
token   | W

### zline (local)
command | `/gline (-)<domain> <time> :<reason>`
--------|---------------------------------------
function| m_zline (s_kline.c) -> calls m_tkl_ui
token   | q