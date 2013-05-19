command | `/sethost <hostname>`
--------|-----------------------
function| m_sethost (s_unreal.c)
token   | AA

### description
* This performs a [mode](MODE#usermodes) +x function to set hostname to whatever you want
* You need local or global IRC operator privileges to use this command
* `<hostname>` must have at least 1 character and 63 characters at maximum. -> `/SetHost Error: Hostnames are limited to 63 characters.` / `Syntax: /SetHost <new host>`
* Only a-z, A-Z, 0-9, '-' & '.' are allowed

### numeric replies
* Returns 481, if you are not an IRC operator `Permission Denied- You do not have the correct IRC operator privileges`