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

--- 

### Unauthorized action (error opcode 4001)  

op code
**00001111 10100001 : 4001 : Unauthorized action**  

This error is returned when an existing action is requested by a not authentified client (creates a warning to authenticate potention threat, cheating/hacking purpose)  

---

### Action refused (error opcode 4003)

op code
**00001111 10100011 : 4003 : Action refused**  

This error is returned when a client tries a not authorized action  

example :  
* Player client tries to send [opcode 2001](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#command-not-found-error-) used to notify the gateway of a new game server cluster (player obvious cannot do this kind of action)  
* Player client tries to send a fighting action while not beeing in combat   
* Server client tries to move a character (huh ?)  

---

### Game server unavailable (error opcode 4010)

op code  
**00001111 10101010 : 4010 : Game server unavailable**  

This error is returned when a client tries to communicate with a game server that is down (see game server wiki to understand the behaviors in this case)  

---  

### Fight server unavailable (error opcode 4011)

op code  
**00001111 10101011 : 4011 : Fight server unavailable**  

Same than [previous](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#game-server-unavailable-error-opcode-4010) opcode, triggered when client tries to communicate with a down fight server.  

---

### Babble channel unknown (error opcode 4021)  

op code  
**00001111 10110101 : 4021 : Babble channel unknown**  

Player client is trying to communicate through a non existing babble channel

---

### Babble channel : auth failed (error opcode 4022)

op code  
**00001111 10110010 : 4022 : Babble channel : private auth failed**  

Player isn't authorized to communicate through this channel  

---