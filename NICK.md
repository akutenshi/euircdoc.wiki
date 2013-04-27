command |  function  | token
--------|------------|------
`/NICK <newnick>` | m_nick (s_user.c) | `&`


### description: 
 * changes your nickname. 
 * Returns an error when
  * nickname matches a Q:line and you have not the right privileges to use it -> `<nick> Erroneous Nickname: <reason>`  
  * no nick is given -> `/nick: insufficient parameters`
  * nickname contains illegal characters. Allowed are: 0-9,a-z,A-Z,-,[,],\,`,^,{,} nick MUST start with a lower case or upper case letter