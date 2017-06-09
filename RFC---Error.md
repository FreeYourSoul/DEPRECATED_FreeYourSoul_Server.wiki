# RFC - ERROR  

This page has for purpose to explain each error that can be returned by the server gateway and explain in which situation those errors can occur.  

The Op Code is on 2 bytes :  
Example of display of opcode  
**opcode bits** : opcode int : action  
**00000000 00000000** : 0000 : label  

## Errors  

### Command Not Found (error opcode : 4004)  

op code
**00001111 10100100 : 4004 : Command not found  **

This error is returned in case the action (opcode of request) send by the client (server client or player client) doesn't exist.  


### Unauthorized action (error opcode 4001)  

op code
**00001111 10100001 : 4001 : Unauthorized action**  

This error is returned when an existing action is requested by a not authentified client (creates a warning to authenticate potention threat, cheating/hacking purpose)  

### 


