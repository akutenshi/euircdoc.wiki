* command: `/NICK <newnick>`
* function: m_nick (s_user.c)
* token: `&`

### description: 
 * changes your nickname. 
 * Returns an error when
  * nickname matches a Q:line and you have not the right privileges to use it -> `<nick> Erroneous Nickname: <reason>`  
  * 