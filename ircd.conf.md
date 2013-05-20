The ircd configuration file has various configuration items in it, which are in a format beginning with a letter and a colon. Comment lines start with a #.

### items

Letter | what is it?                                                     example
-------|------------------------------------------------------------------------------------------------
A      | `A:Location.. City, Country:Admin..... Nick:Test`
 | Administrator Info  
M      | `M:hostname:IP:Description Of Your Server:7000`
 | Server info and default port  
Y      | `Y:class id:ping frequency:connect frequency:max connections:max sendq`
 | Defines connection classes. The id is used in I- and C/N-lines to identify which connection class is used. The ping frequency is the time (in seconds) between ping requests (to verify that the connection is still alive). Connect frequency is the time between automatic connection attempts for server connections (should be zero for client connection classes). Max connections is self explanatory. The "sendq" is the amount of data (in bytes) that is allowed to be pending going out to a connection in that class before the server will close it (with a message such as "Sendq exceeded").  
I      | `I:IP-address-mask:optional password:domain-mask::connection class (opt)`
 | What clients are allowed to connect to this server? Additionally, they define what connection class (defined by Y-lines) the client is placed in. You may leave the password field blank.  
O/o    | `O:ident@hostname:password:nickname:access flags:connection class` `o:ident@hostname:password:nickname:access flags:connection class`
 | Defines global(O) and local(o) operator lines. Password can be a RSA1 hash only, tls only or RSA1&tls combined. The access flags define the modes you get with the /[oper](OPER) command. The connection class is as specified in the Y-lines. Example for a global o:line with RSA1 and tls combined password: `O:*:{tls.cn+sha1}email,hash:nick:flags:class`


