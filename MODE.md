command |  `/mode [<nick> or <#channel>] [+ or -]<flags> <options>`
--------|----------------------------------------------------------------------------------------------
function| m_mode (channel.c) for channels calls m_umode (s_user.c) when first parameter not a channel 
token   | G

### description
* sets various modeflags for nick or channel
* you may set a modeflag by using + and remove it by using -
* you may show channel mode list by using the modeflag without + or -. When you are not a services admin, you must be on the channel to use this -> e.g. `/mode #channel b` shows ban list
* the permission to set various modes depends on your status on the network/channel etc. **Anyway ... servers have permission for all modes (services admins may set modes via operserv)**
* does not every time return an error when you have not the right privileges to set a mode 

### channelmodes  
permissions:  
* h - halfop,op,admin,founder
* o - op,admin,founder
* a - admin,founder
* q - founder  

* O - oper
* N - netadmin
* U - u:lined service

mode | command | description | perm.
-----|---------|-------------|------------
a    | add:`/mode <#channel> +a <nick>`  remove:`/mode <#channel> -a <nick`  list:`/mode <#channel> a`| add/remove a user to/from channel admin list or show the channel admin list. Nobody can kick this user from the channel except the founder and opers.    | q
b    | add:`/mode <#channel> +b <nick!user@host>`  remove:`/mode <#channel> -b <nick!user@host>`  list:`/mode <#channel> b` | add/remove a hostmask to/from channels ban list. Users matching this mask can not send messages to the channel and they are not able to [JOIN](JOIN) the channel. Channel owner, admin, op, halfop and voiced users can send messages to the channel even if they match a banned hostmask. returns error: ` Cannot send to channel (you are banned)` [more...](Channelmode b) | h
c    | add:`/mode <#channel> +c`  remove:`/mode <#channel> -c`| blocks/allowes messages with color codes.  returns error: ` Cannot send to channel ` `(Colour is not permitted)` Cannot set with +S together.  | o
e    | add:`/mode <#channel> +e <nick!user@host>`  remove:`/mode <#channel> -e <nick!user@host>`  list:`/mode <#channel> e` | add/remove an entry to/from exception list. User matching an exception can join a channel even if he also match an entry on ban list. | h
f    | add:`/mode <#channel> +f [*][lines:sec]`  remove:`/mode <#channel> -f`  | Add/remove flooding limit to channel. If a user exceeds the specified number of lines in dependence on the allowed seconds, the server kicks the user from the channel. If * is given, the server will set a ban, too.   | o
h    | add:`/mode <#channel> +h <nick>`  remove:`/mode <#channel> -h <nick>` | gives/takes from an user channel half op privileges | o
i    | add:`/mode <#channel> +i`  remove:`/mode <#channel> -i` | set/unset the channel invite only. Only user matching an +I mask or were invited with `/invite <nick>` (temp) can join the channel | h
k    | add:`/mode <#channel> +k <key>`  remove:`/mode <#channel> -k <key>` | add/remove the channel key. If set user can only join with `/join <#channel> <key>`. Ircops can join with `/join -f <#channel>` | o
l    | add:`/mode <#channel> +l <limit>`  remove:`/mode <#channel> -l` | add/remove an user limit to/from the channel. If limit is reached, no more users can join the channel. | o
m    | add:`/mode <#channel> +m`  remove:`/mode <#channel> -m` | Set/unset the channel moderated. If moderated only voiced users and higher, ircops joined with `/join -s` and Netadmins can send messages to the channel.  | h
n    | add:`/mode <#channel> +n` remove:`/mode <#channel> -n` | Set/remove "no external messages" option to/from the channel. If set, only users, who joined the channel, can send messages to the channel. This mode is set automatically when the channel will be registered via [chanserv](CHANSERV) | h
o    | add:`/mode <#channel> +o <nick>`  remove:`/mode <#channel> -o <nick>`  list:`/mode <#channel> o` | add/remove a user to/from channel operator list or show the channel operator list. The user can only kicked by other channel ops, the founder, channel admins and opers. | a
p    | add:`/mode <#channel> +p`  remove:`/mode <#channel> -p` | Set/unset the channel private. If private modeflag is set, the channel is invisible on /[whois](WHOIS) and will be shown in /[list](LIST) without topic. You can not set mode +p and +s on the same channel. If one of both modeflags is set the other one will be unset. Opers every time see private channels in any list, whois, names. | o
q    | add:`/mode <#channel> +q <nick>`  remove:`/mode <#channel> -q <nick>` | Give/take from an user channel owner status. [Chanserv](CHANSERV) sets automatically +q to the user, who registered the channel. | q
r    | | [Chanserv](CHANSERV) sets this mode automatically when user registers the channel and can not removed by the MODE command. | U
s    | add:`/mode <#channel> +s`  remove:`/mode <#channel> -s` | Set/unset the channel secret. If secret is set, the channel does not appear on `/[whois](WHOIS)` and additionally hided in any '/[list](LIST)` command. The server acts as if the channel does not exist. You can not set mode +p and +s on the same channel. If one of both modeflags is set the other one will be unset. Opers every time see secret channels in any list, whois, names. | o
t    | add:`/mode <#channel> +t`  remove:`/mode <#channel> -t` | If this mode is set only channel operators can set/change the topic of the channel. Regardless of that opers can set the topic via `/[topic](TOPIC)`. But if they do not have channel operator status a report will send to &OPERMODES with the following line: `OperTopic [IRCop: <nick>] - ` `[Channel: <#channel>] - [Topic: <text>]` | h
u    |  |   |
v    | add:`/mode <#channel> +v <nick>`  remove:`/mode <#channel> -v <nick>` | Give/take from an user voice. With voice the user can send messages to the channel even if banned or the channel is moderated. | h
w    | add:`/mode <#channel> +w <word>`  remove:`/mode <#channel> -w <word>`  list:`/mode <#channel> w` | Add/remove a <word> to/from the channels badword list (+W needed). You can use wildcards `?` (one char) and `*` (unlimited number of chars). E.g.: *word* will match every message, that contains "word", like "Mighty s**word**s are cool". Regardless to that Channel owner, admin and ops can send messages even with a badword matched entry. | o
x    |  |   |
A    | see [SAMODE](SAMODE) | Set the channel admin-only. Only users with usermode A,N,C or a set can join. | N
B  | add:`/mode <#channel> +B <#channel2>`  remove:`/mode <#channel> -B` | Add a ban forwarding channel to the channel. Users who are banned will be forwarded to this channel. You need channel admin (!) or channel owner (*) privileges on target channel. | q
C    | add:`/mode <#channel> +C`  remove:`/mode <#channel> -C` | If this mode is set channel CTCP is forbidden. | o
H    | add:`/mode <#channel> +H`  remove:`/mode <#channel> -H` | If this mode is set invisible join is not allowed. You can not perform a /[join](JOIN) -i | O
I    | add:`/mode <#channel> +I <nick!user@host>`  remove:`/mode <#channel> -I <nick!user@host>` | Add/remove an entry on channels invite list. User matching these entries can join the channel with mode +i is set without prior invited via /invite | h
K    | add:`/mode <#channel> +K`  remove:`/mode <#channel> -K` | If this mode is set nobody can knock on the channel (/[knock](KNOCK)) when it is invite only (+i). | o
L    | add:`/mode <#channel> +L <#channel2>`  remove:`/mode <#channel> -L` | If the channel limit (set by /mode +l) is reached, users will be forwarded to the defined channel. Requires +l. | q
N    | add:`/mode <#channel> +N`  remove:`/mode <#channel> -N` | If this mode is set no nickchanges are allowed while a user is on this channel. -> `Cannot change nickname while on <#channel> (+N)`  Regardless to that netadmin and channelowner can change nickname while on this channel. | o
O    | see [SAMODE](SAMODE) | Set the channel oper-only. Only users with modeflag o or O set can join. | N
Q    | add:`/mode <#channel> +Q`  remove:`/mode <#channel> -Q` | If this mode is set no kicks are allowed on the channel | o
R    | add:`/mode <#channel> +R`  remove:`/mode <#channel> -R` | If this mode is set only user with a services registered nickname can join the channel. Does not assign to netadmins. | o
S    | add:`/mode <#channel> +S`  remove:`/mode <#channel> -S` | If this mode is set all color codes will be tripped from messages to the channel. Cannot be set with +c together. | o
T    | add:`/mode <#channel> +T`  remove:`/mode <#channel> -T` | If this mode is set you can only join with a secure connection (umode +T) | q
U    |   |   |
V    | add:`/mode <#channel> +V`  remove:`/mode <#channel> -V` | If this mode is set invites (/invite) are not allowed. Usually use this mode with +i together. | V
W    | add:`/mode <#channel> +W`  remove:`/mode <#channel> -W` | Set the badword list for the channel. | q 
X    | see [SAMODE](SAMODE) | If set the channel will not expire. | N  
Y    | add:`/mode <#channel> +Y`  remove:`/mode <#channel> -Y` | Set/unset the channel quiet. If quiet is set you see no parts and joins on this channel and you see only yourself in nicklist. | q 




* you can set up to x(x -> see 005:[MODES](ISUPPORT)) modeflags at the same time -> e.g.: `/mode <#channel> +aa-a+bII user1 user2 user3 *!*@host *!*@hostxy *!user@hostyz`  
Adds user1 and 2 to channel admin list, removes user3 from channel admin list, adds `*!*@host` to channel ban list and adds `*!*@hostxy` and `*!user@hostyz` to channels invite list. 
* NetAdmins and services can always send messages to channels via /[privmsg](PRIVMSG), no matter which modeflags are set that would normally prevent this. The same applies to ircops, who joined the channel with /[join -s](JOIN) (except modeflag +n ;-) )

--------------------------------------------------------------------------------------------------------

### usermodes
* Via /mode you only may set mode flags for your own nick independently of what target nick you give.  

permissions:  
* y - user
* O - (local) oper
* s - services
* S - server 
* C - communitymanager 

NOTE: "set" means who may set the mode. "Unset" means who may unset the mode.

mode | command | description  |  set  | unset
-----|---------|--------------|-------|-----
1    | remove:`/mode <nick> -1` | Marks user as a developer on euIRCnet. Add line to /whois `<nick> is a Developer on euIRCnet`. See /[OPER](OPER) for further information. This mode sets additionally +Owhs | S | y 
a    | remove:`/mode <nick> -a` | Marks user as a servicesadmin. Add line to /[whois](whois) `<nick> is a Services Administrator on euIRCnet` | S | y
c    | add:`/mode <nick> +c`  remove:`/mode <nick> -c` | Set compatibility mode. Displays prefixes for admin (!) and founder (*) as @. | y | y
d    | add:`/mode <nick> +d`  remove:`/mode <nick> -d` | Set deaf mode. With this mode set you do not receive channel messages | y | y
h    | add:`/mode <nick> +h`  remove:`/mode <nick> -h` | Marks you as a help operator. Add lines to /whois `<nick> is available for help` (only shown if not [away](AWAY)) and `<nick> is a Help Operator on euIRCnet` | O | y
i    | add:`/mode <nick> +i`  remove:`/mode <nick> -i` | Marks you as invisible. You will not be shown on /[NAMES](NAMES) or /[WHO](WHO) Lists. You get this mode automatically on connect. | y | y 
j    | | Marks you as a java user. You get this mode when you connect via java applet. You can not remove this mode | S | -
n    | | With this mode set you are not able to change your nick. Normally set by the community feature | C | -
o    | remove:`/mode <nick> -o` | Marks you as an global irc operator. Adds line to  /whois: `<nick> is an IRC Operator on euIRCnet`. See /[OPER](OPER) for further information. | S | y
p    | add:`/mode <nick> +p`  remove:`/mode <nick> -p` | With this mode set you do not receive messages send by /[privmsg](PRIVMSG), /[query](QUERY) and /[notice](NOTICE) - formally known as private messages. Returns error when you have this mode flag set, try to send those messages and you are not an oper: `You don't want private messages, why trying to send some?`. Returns error when you send those message to someone with this mode flag set and it is not an oper: `<nick> don't want private messages.` | y | y
q    | add:`/mode <nick> +q`  remove:`/mode <nick> -q` | This mode sets you kick-protected. Nobody (except netadmin) can kick you from a channel via /[KICK](KICK). | O | O
(r)    | | Marks your nick as registered. Add line to /(whois)[WHOIS] `<nick> is a registered nick` | s | s 
s    | add:`/mode <nick> +s`  remove:`/mode <nick> -s` | With this mode flag set you will receive server notices. | y | y
(t)    | | This mode flag will be set to show that an user has a vhost set. You can unset this mode via remove mode flag x.  | S | y
w    | add:`/mode <nick> +w`  remove:`/mode <nick> -w` | With this mode flag set you will receive wall op notices. | y | y
x    | add:`/mode <nick> +x`  remove:`/mode <nick> -x` | This mode flag masks your real host. That means no normal user see your host/ip address. You get this mode flag automatically on connect. | y | y
A    | add:`/mode <nick> +A`  remove:`/mode <nick> -A` | Marks you as a Server Administrator. Adds line to  /whois: `<nick> is a Server Administrator on euIRCnet`. See /[OPER](OPER) for further information. In contrast to mode flag o you can set this mode again after unset it while you leave +o set. | S | y
B    | add:`/mode <nick> +B`  remove:`/mode <nick> -B` | Marks user as a Bot. Add line to /whois `<nick> is a BOT on euIRC`. Send a notice to &LOCAL -> `Client has become a Bot on euIRCnet: <nick> (<e-mail>)` | y | y
C    | add:`/mode <nick> +C`  remove:`/mode <nick> -C` | Marks you as a CO Administrator. Adds line to  /whois: `<nick> is a CO Administrator on euIRCnet`. See /[OPER](OPER) for further information. In contrast to mode flag o you can set this mode again after unset it while you leave +o set.| S | y
H    | add:`/mode <nick> +H`  remove:`/mode <nick> -H` | Hide your oper modes from /[whois](WHOIS). NO ONE may see your oper information. Nevertheless, other opers see the usermodes you've set ... | O | O
I    | add:`/mode <nick> +I`  remove:`/mode <nick> -I` | Hide the channels you are on from your [whois](WHOIS) output. Anyway ... you and any oper may see your channels and any other person, who is on the same channel as you may also see this channel in your [whois](WHOIS). | y | y
N    | add:`/mode <nick> +N`  remove:`/mode <nick> -N` | Marks you as a Network Administrator. Adds line to /[whois](WHOIS): `<nick> is a Network Administrator on euIRCnet`. See /[OPER](OPER) for further information. In contrast to mode flag o you can set this mode again after unset it while you leave +o set. | S | y
O    | remove:`/mode <nick> -O` | Marks you as a Local Operator. Adds line to /[whois](WHOIS): `<nick> is a Local Operator on euIRCnet`. See /[OPER](OPER) for further information. | S | y
P    | add:`/mode <nick> +P`  remove:`/mode <nick> -P` | With this mode set you do not receive messages from outside your community send by /[privmsg](PRIVMSG), /[query](QUERY) and /[notice](NOTICE) - formally known as private messages. Returns error when you have this mode flag set, try to send those messages to someone outside the community and you are not an oper: `You don't want private messages from outside the` ` community (+P). So <nick> can't answer you. ` `No message delivered.` Returns error when you send those messages to someone, who is member of a community with this mode flag set and it is not an oper: `<nick> don't want private messages from outside the community.` | y | y
R    | | If this mode is set, your connection is marked as restricted. That means that you can not change your nick via /[nick](NICK) and you do not gain channel operator status when join a prior non existent channel. Additionally you cannot change the topic of a channel, you cannot invite users to a channel, you cannot kick users from channel. This mode flag can not be removed. | S | - 
S    | | This mode flag marks network services (e.g. spamscanner). The service is kill protected. No one except Ulined services and netadmins can kill this user. Has no flooding limit. Compared with +Z it adds line to /[whois](WHOIS): `<nick> is a Network Service on euIRCnet` | S | S
T    | | Marks you as using a secure connection via ssl. Adds line to /[whois](WHOIS): `<nick> is using a secure connection (ssl)` or if you added a valid client certificate: `<nick> is using a secure connection (cert)`. This mode flag can not be removed. | S | -
U    | | Marks you as being a community member. This mode flag can not be removed. | S | - 
W    | add:`/mode <nick> +W`  remove:`/mode <nick> -W` | With this mode flag set you get a notice when someone does a /[whois](WHOIS) or /[who](WHO) on you. You can add/remove this mode flag while any of these mode flags are set: o, O, h | O | O 
Z    | | This mode flag marks network services (e.g. spamscanner). Can /[join](JOIN) as many channels as it wants. Compared with +S it adds line to /[whois](WHOIS): `<nick> is a Network Service on euIRCnet` | S | S

* oper modes, which add a line to /[whois](WHOIS) output, will replace their corresponding line in ascending order. E.g.: umode +oA -> whois: `<nick> is a Server Administrator on euIRCnet`  
Order is: h <- O <- o <- A <- C <- a <- N <- S&Z

#### dependencies
Some user modes have dependencies from other user modes. That means when you unset the basic mode the server automatically remove the dependent modes too.

mode | depends on
-----|-----------
a    | o
A    | o
N    | o
W    | h (if not +o)
H    | o
1    | O
t    | x