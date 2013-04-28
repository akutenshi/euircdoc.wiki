command |  `/mode [<nick> or <#channel>] [+ or -]<flags>`
--------|----------------------------------------------------------------------------------------------
function| m_mode (channel.c) for channels calls m_umode (s_user.c) when first parameter not a channel 
token   | G

### description
* sets various modeflags for nick or channel
* you can set a modeflag by using + and remove it by using -
* you can show channel mode list by using the mode without + or -. When you are not a services admin you must be on the channel to use this -> e.g. `/mode #channel b` shows ban list
* the permission to set various modes depends on your status on the network/channel etc.
* does not every time return an error when you have not the right privileges to set a mode 
* you can set up to x modeflags at the same time defined in [ISUPPORT](ISUPPORT) MODES -> e.g.: `/mode <#channel> +aa-a+bII user1 user2 user3 *!*@host *!*@hostxy *!user@hostyz`

### channelmodes
mode | command | description                                      | permission
-----|---------|----------------------------------------|-----------
a    | `/mode <#channel> +a <nick>`  `/mode <#channel> -a <nick`  `/mode <#channel> a`| add/remove a user to/from channeladmin list. No one can kick this user from the channel except the founder and opers    | founder, svsadmin
b    |                                                     |


