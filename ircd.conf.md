The ircd configuration file has various configuration items in it, which are in a format beginning with a letter and a colon. Comment lines start with a #.

### items

Letter | what is it?                                                   
-------|------------------------------------------------------------------------------------------------
A      | `A:Location.. City, Country:Admin..... Nick:Test`
 | Administrator Info  
M      | `M:hostname:IP:Description Of Your Server:7000`
 | Server info and default port  
Y      | `Y:class id:ping frequency:connect frequency:max connections:max sendq`
 | Defines connection classes. The id is used in I-, O/o- and C/N-lines to identify which connection class is used. The ping frequency is the time (in seconds) between ping requests (to verify that the connection is still alive). Connect frequency is the time between automatic connection attempts for server connections (should be zero for client connection classes). Max connections explains the maximum connections allowed for correspondending line. The "sendq" is the amount of data (in bytes) that is allowed to be pending going out to a connection in that class before the server will close it (with a message such as "Sendq exceeded").  
I      | `I:IP-address-mask:optional password:domain-mask::connection class (opt)`
 | What clients are allowed to connect to this server? Additionally, they define what connection class (defined by Y-lines) the client is placed in. You may leave the password field blank.  
O/o    | `O:ident@hostname:password:nickname:access flags:connection class` `o:ident@hostname:password:nickname:access flags:connection class`
 | Defines global(O) and local(o) operator lines. ident@host defines the hostmask the user should match for using this oline. Set a * for allowing any host. Password can be a SHA1 hash only, tls only or SHA1&tls combined. The nickname is the nickname you have to give along with /[oper](OPER) command. It may but does not have to match your current nickname on irc. The access flags define the modes you will get via /[oper](OPER) command. The connection class is as specified in the Y-lines. Example for a global o:line with RSA1 and tls combined password: `O:*:{tls.cn+sha1}email,hash:nick:flags:class`
C/N | `C:hostname:password:server name:port:connection class`  `N:hostname:password:server name:hostmask:connection class`
  | C/N-lines are connections to other servers. The C-line defines what servers your server can connect to and the N-line defines what servers your server allows incoming connections from. They must be used in pairs. The port is used to identify which port your server will try to connect to automatically. The connection class is numeric and defined in the Y-lines. On euirc we use class id 50 for non auto connection and 51 for auto connections



